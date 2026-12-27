# AI prompt: write a Bambda filter

Paste this into Claude (or any assistant) when you want a filter and do not
want to write Java by hand.

```
Write me a Burp Suite Bambda filter for the HTTP history Scripts tab.
Return true only for requests whose body contains a "role" field whose
value is not "customer". Plain Java, no comments.
```

Then paste the result into: Proxy > HTTP history > Filter bar > Scripts > Apply.
See bambdas/04-role-not-customer.bambda for the output it produces.
