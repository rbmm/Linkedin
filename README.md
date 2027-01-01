# How LinkedIn’s Support System Traps Restricted Accounts

If your LinkedIn account is **Restricted** (but **not final**) and you try to submit a support form ( [TS-EPR](https://www.linkedin.com/help/linkedin/ask/TS-EPR),  [li-default-new](https://www.linkedin.com/help/linkedin/ask/li-default-new),  [sdsupport](https://www.linkedin.com/help/linkedin/ask/sdsupport),  [ppq](https://www.linkedin.com/help/linkedin/ask/ppq),  [TS-RHA](https://www.linkedin.com/help/linkedin/ask/TS-RHA),  [ts-f-appeal](https://www.linkedin.com/help/linkedin/ask/ts-f-appeal), etc.) using the email associated with that account, you get a popup:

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
    if (IsRestricted(account) && /* IsFakeRelatedRestriction(account) && */ !IsAppealLimitReached(account)) {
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

*are exist check for IsFakeRelatedRestriction(account) under question, because checked only on fake related restriction*

!["Account Login Restricted, appeal limit not reached."](https://raw.githubusercontent.com/rbmm/Linkedin/refs/heads/main/403-1.png)

```
HTTP/1.1 403 Forbidden
Date: Tue, 22 Dec 2026 19:43:43 GMT
Content-Type: text/plain; charset=utf-8
Transfer-Encoding: chunked
Connection: keep-alive
Vary: Accept-Encoding
Server: cloudflare
Strict-Transport-Security: max-age=31536000
X-Content-Type-Options: nosniff
X-Frame-Options: sameorigin
Content-Security-Policy: default-src 'none'; connect-src 'self' *.licdn.com *.linkedin.com wss://*.linkedin.com www.recaptcha.net/recaptcha/api2/clr www.google.com/recaptcha/; img-src data: blob: * 'self' *.licdn.com; font-src data: * 'self' *.licdn.com; style-src 'unsafe-inline' 'self' static.licdn.com static-exp1.licdn.com static-exp2.licdn.com static-exp3.licdn.com; script-src 'report-sample' 'sha256-UC6zdmue7Ocse8F/cUL+JEOoLqqZOyyEzZ3HD3Y2I6w=' 'sha256-3woF8BZ54TeXM+czaH3aXoaJsVpiamuAKFsXDykAR/Q=' 'sha256-RFqsjmAF1N5LnfpaHFvPqFlVkeIS/DtTAFor+JjJJVc=' 'sha256-7ojONDInBXepmir5mohQl8otQD3XROkfnfXN9a9zOEk=' 'sha256-PyCXNcEkzRWqbiNr087fizmiBBrq9O6GGD8eV3P09Ik=' static.licdn.com static-exp1.licdn.com static-exp2.licdn.com static-exp3.licdn.com platform.linkedin.com platform-akam.linkedin.com platform-ecst.linkedin.com platform-azur.linkedin.com www.gstatic.com/recaptcha/api2/ www.gstatic.com/recaptcha/releases/ www.gstatic.cn/recaptcha/api2/ www.gstatic.cn/recaptcha/releases/ www.recaptcha.net/recaptcha/api.js www.recaptcha.net/recaptcha/enterprise.js www.google.com/recaptcha/enterprise.js www.google.com/recaptcha/api.js; object-src 'none'; media-src blob: * 'self' *.licdn.com; worker-src blob: static.licdn.com static-exp1.licdn.com static-exp2.licdn.com static-exp3.licdn.com; frame-src blob: lnkd-communities: voyager: 'self' *.licdn.com *.licdn.cn *.linkedin.com www.youtube-nocookie.com www.recaptcha.net www.google.com/recaptcha/ recaptcha.google.com/recaptcha/; frame-ancestors 'self' *.linkedin.biz *.www.linkedin.com:* li.crm.dynamics.com help.linkedin.com; report-uri https://www.linkedin.com/security/csp?f=glh
X-Li-Fabric: prod-lor1
Report-To: {"group":"network-errors","max_age":2592000,"endpoints":[{"url":"https://www.linkedin.com/li/rep"}],"include_subdomains":true}
NEL: {"report_to":"network-errors","max_age":1296000,"success_fraction":0.00066,"failure_fraction":1,"include_subdomains":true}
Pragma: no-cache
Expires: Thu, 01 Jan 1970 00:00:00 GMT
Cache-Control: no-cache, no-store, no-transform
X-Li-Pop: cf-prod-lor1-x
X-Li-Proto: http/1.1
X-LI-UUID: AAZjPjEcoVeDYj8W/cmLNQ==
Set-Cookie: PLAY_LANG=ru; Path=/
Set-Cookie: lang=v=2&lang=ru-RU; Domain=.linkedin.com; Path=/; Secure; SameSite=None
Set-Cookie: bcookie="v=2&0a333aaf-a5c3-44a3-88b1-ecdde313c303"; domain=.linkedin.com; Path=/; Secure; Expires=Wed, 22-Dec-2027 19:43:43 GMT; SameSite=None
Set-Cookie: bscookie="v=1&20221017170636c6aa3bfd-aaa4-4c10-862f-fda9bea91a9cAQEKXqZ7IhquuTuL5SdHQvXSaHGhx-pd"; domain=.www.linkedin.com; Path=/; Secure; Expires=Wed, 22-Dec-2027 19:43:43 GMT; HttpOnly; SameSite=None
cf-cache-status: DYNAMIC
CF-RAY: a6e19df759085855-WAW
alt-svc: h3=":443"; ma=86400

86
{"status":"Forbidden","message":"Account Login Restricted, appeal limit not reached.","redirectUrl":"/help/linkedin/answer/a1617196/"}
```
and yet separate about "cache"
```
Pragma: no-cache
Expires: Thu, 01 Jan 1970 00:00:00 GMT
Cache-Control: no-cache, no-store, no-transform
```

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

> **The Zero-DevTools Trick: How to Tell If You Were Flagged as "Fake"**
>
> Even though both outcomes return a `403 Forbidden`, the backend only includes a `redirectUrl` when the restriction is fake-related. Because the frontend automatically follows that redirect, **you don't even need DevTools to inspect the JSON**—the UI behavior gives it away immediately:
>
> * **Error pop-up + redirect** (to [/help/linkedin/answer/a1617196/](https://www.linkedin.com/help/linkedin/answer/a1617196/)) → **Fake-related restriction** (name, photo, identity) with an active appeal window.
> * **Error pop-up only** (you stay on the same page) → **Non-fake restriction** (e.g., automation/spam) *or* your appeal limit is already exhausted.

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
