# Advanced Burp Suite + Automating Vulnerability Discovery

Every script and AI prompt from the DeDefence video, free to copy and paste.
Channel: https://youtube.com/@dedefence

These are small, readable automations for Burp Suite. Bambdas are tiny Java
filters and actions. BChecks are custom scanner rules. The AI prompts show how
to get an assistant to write new ones for an app's own business logic.

## The one rule

A tool gives you a lead, not a finding. Every hit here gets confirmed by hand
in Repeater before it goes in a report. The automation finds the spot fast. You
still look the bug in the eye.

## Practice targets only

Everything here was built and tested against OWASP Juice Shop (local) and
PortSwigger Web Security Academy labs. Only run these against apps you own or
are authorised to test.

- Juice Shop (run locally): `docker run -d -p 3000:3000 bkimminich/juice-shop`
- PortSwigger labs: https://portswigger.net/web-security

## What is inside

### bambdas/  (paste into Proxy > HTTP history > Filter bar > Scripts)
- `01-params-not-cookies.bambda` first filter, shows in-scope requests with a
  real parameter and ignores the session cookie
- `02-ssrf-url-in-param.bambda` shows requests where a parameter holds a URL
  (your SSRF surface)
- `03-sql-error-in-response.bambda` flags responses leaking a database error
- `04-role-not-customer.bambda` AI-written, catches "role" mass assignment
- `05-auth-vs-anon-compare.bambda` custom action, resends with no auth and logs
  whether the app still answers

### bchecks/  (Extensions > Custom scan checks > New, paste, save, then run an active scan)
- `negative-quantity.bcheck` active check, injects a negative quantity and
  reports if the server accepts it (business-logic bug)
- `leaked-aws-key.bcheck` passive check, reports an AWS key in any response
  (the anatomy example from the video)

### prompts/  (how to make the AI write your scripts)
- `01-ai-bambda-role-filter.md` prompt that produced the role filter
- `02-ai-bcheck-negative-quantity.md` prompt that produced the working BCheck

## Where Bambdas can run

A Bambda is not only a filter. The same few lines of Java can run in four spots:
a proxy history filter, a custom table column, a match-and-replace rule, and a
custom action. Save your favourites in Extensions > Bambda library.

## Links

See LINKS.md for every official repo and extension used in the video.

## Licence

Scripts here are yours to use and adapt. The official PortSwigger and
third-party repos keep their own licences, check each one.
