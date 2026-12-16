# How LinkedIn’s Support System Traps Restricted Accounts

If your LinkedIn account is **Login Restricted** (not final) and you try to submit a support form ( [TS-EPR](https://www.linkedin.com/help/linkedin/ask/TS-EPR),  [li-default-new](https://www.linkedin.com/help/linkedin/ask/li-default-new),  [sdsupport](https://www.linkedin.com/help/linkedin/ask/sdsupport),  [ppq](https://www.linkedin.com/help/linkedin/ask/ppq),  [TS-RHA](https://www.linkedin.com/help/linkedin/ask/TS-RHA),  [ts-f-appeal](https://www.linkedin.com/help/linkedin/ask/ts-f-appeal), etc.) using the email associated with that account, you get a popup:

> *"We’re sorry. There was an error creating your case. Please try again."*
!["We’re sorry. There was an error creating your case. Please try again."](https://raw.githubusercontent.com/rbmm/Linkedin/refs/heads/main/er0.png)

Usually, the page then redirects you to [/help/linkedin/answer/a1617196/](https://www.linkedin.com/help/linkedin/answer/a1617196/).

However, if you submit the exact same form from the same device, IP, browser, and session, changing **only the email** to one not linked to the account, the ticket goes through immediately (`Reference # YYMMDD-N`). This proves the block is tied strictly to the account’s email status, not your network or browser fingerprint.

---

## What the Server Actually Returns

Clicking submit sends a `POST` request to `/help/<instance>/api/ticket/new`. On any server error, the frontend displays the `toast_error_submit` popup. Specifically on `HTTP 403 (Forbidden)`, it parses the JSON and executes `redirect(e.redirectUrl)` if present.

Hooking `window.fetch` in DevTools reveals the exact JSON payloads returned by the backend:

```javascript
(() => {
  const origFetch = window.fetch;
  window.fetch = async (...args) => {
    const response = await origFetch(...args);
    const url = typeof args[0] === 'string' ? args[0] : args[0]?.url || '';
    if (url.includes('/api/ticket/new')) {
      console.log(`[TICKET RESPONSE ${response.status}]`, await response.clone().text());
    }
    return response;
  };
})();
```

### Observed error responses:
1. `{"status":"Forbidden","message":"Account Login Restricted, appeal limit not reached.","redirectUrl":"/help/linkedin/answer/a1617196/"}`
2. `{"status":"Forbidden","message":"Restricted fake account appeal submission is not eligible for unrestricted or non-Fake related restriction."}`
3. `{"status":"TooManyRequests","message":"Too many requests made."}` *(rate limiter)*

---

## Reconstructing the Backend Logic

Based on dozens of controlled tests across different accounts (varying restriction types, appeal limit reached vs. not reached states, linked vs. unlinked emails) and corroborated by public user reports (
[Linus Tech Tips](https://linustechtips.com/topic/1580277-linkedin-is-asking-for-a-government-issued-id/), 
[Vas3k Club](https://vas3k.club/post/32681/) ), 
we can reconstruct the approximate server-side validation logic. *(Note: This is obviously a behavioral reconstruction, not leaked source code; the real backend likely includes additional edge-case checks).*

### 1. Standard Forms (`li-default-new`, `TS-EPR`, `sdsupport`, `ppq`, `TS-RHA`)

```javascript
RESPONSE standard_form(EMAIL email) {
  if (ACCOUNT account = GetAccountByEmail(email)) {
    if (IsRestricted(account) && !IsAppealLimitReached(account)) {
      return {
        "status": "Forbidden",
        "message": "Account Login Restricted, appeal limit not reached.",
        "redirectUrl": "/help/linkedin/answer/a1617196/"
      };
    }
  }
  return { "status": "success", "incidentId": GetId(CreateTicket()) };
}
```

**The Catch-22:** You cannot submit a ticket using your account's email while you still have the right to appeal. Ironically, the moment your restriction becomes permanent (appeal limit reached), the `if` condition fails, and the system lets you create tickets freely.

!["Account Login Restricted, appeal limit not reached."](https://raw.githubusercontent.com/rbmm/Linkedin/refs/heads/main/403-1.png)

### 2. The Diagnostic Form (`ts-f-appeal`)

```javascript
RESPONSE ts_f_appeal(EMAIL email) {
  if (ACCOUNT account = GetAccountByEmail(email)) {
    if (IsRestricted(account) && IsFakeRelatedRestriction(account) && !IsAppealLimitReached(account)) {
      return {
        "status": "Forbidden",
        "message": "Account Login Restricted, appeal limit not reached.",
        "redirectUrl": "/help/linkedin/answer/a1617196/"
      };
    }
  }
  return {
    "status": "Forbidden",
    "message": "Restricted fake account appeal submission is not eligible for unrestricted or non-Fake related restriction."
  };
}
```

**The Diagnostic Hack:** Under all observed conditions, `ts-f-appeal` acts as a dead end, consistently returning `403 Forbidden`. However, it works as a diagnostic probe to uncover your ban type:
* `"Account Login Restricted, appeal limit not reached"` → Flagged as a fake account (name, photo, etc.), appeal window still open.
* `"not eligible for unrestricted or non-Fake related restriction"` → Either a non-fake restriction or your appeal limit is already reached.

!["Restricted fake account appeal submission is not eligible for unrestricted or non-Fake related restriction."](https://raw.githubusercontent.com/rbmm/Linkedin/refs/heads/main/403-2.png)

Although both cases return a 403 (Forbidden) status, a redirectUrl is present in the event of a fake-related restriction.

This provides a visual distinction when submitting the [ts-f-appeal](https://www.linkedin.com/help/linkedin/ask/ts-f-appeal) form and makes it trivial to check for a fake-related restriction:

• If you are **redirected** to [/help/linkedin/answer/a1617196/](https://www.linkedin.com/help/linkedin/answer/a1617196/), it means the account has been flagged with a "fake-related restriction," and the appeal limit has not yet been reached.

• If there is **no redirect** (i.e., only an error pop-up appears, while the page itself remains unchanged), it indicates either a "non-fake" restriction or that the limit for filing appeals has already been exhausted.

---

## Workarounds & The Post-Limit Black Hole

### While Appeal Limit is NOT Reached
Submit a standard form using an unassociated (alternate) email and put your primary email and profile URL in the message body. 
![success](https://raw.githubusercontent.com/rbmm/Linkedin/refs/heads/main/200.png)
Most agents will close it with a canned privacy reply (*"Please contact us directly from the email address registered on the account"*).

Keep opening tickets until you reach a competent agent. They have the permissions to open a new ticket assigned to your primary email, attach your initial inquiry and prior chat log to it, and close the alternate-email ticket. From that point on, communication continues via your registered email, proving account ownership.

### Once Appeal Limit IS Reached (Permanent Ban)
Once a final decision is made on the account (not to be confused with a single ticket closing), you suddenly regain the ability to submit all standard forms using your primary email. However, these tickets enter an unmonitored black hole:
* **Day 0:** You receive two automated bot emails (ticket confirmation + ID request).
* **Days 1–14:** The ticket remains formally open. You can reply ("ping") to the thread without errors, but a human agent never responds.
* **Day ~14+:** The system silently closes the ticket. Replying afterward—using the exact same primary email that created it—triggers an automated bounce:

> *"We're sorry, but your recent update to this support case came from an email address that's not the primary email address associated with the case... ONLY the primary email address used to create the original case can be used to update the case."*
