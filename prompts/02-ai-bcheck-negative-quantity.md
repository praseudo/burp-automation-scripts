# AI prompt: write an ACTIVE BCheck

The trick is to make the check inject the bad value itself, so it finds the
bug on untouched requests instead of only confirming a value you typed in.

```
Here is a raw HTTP request from an app I'm authorised to test. It updates a
shopping basket quantity (the JSON body has a "quantity" field). Write me a
Burp BCheck in the official v1-beta format that:
- is an ACTIVE check (given request), not passive
- re-sends the request with the quantity replaced by a negative number,
  using regex_replace on {base.request.body} so the check injects the value
  itself (do not rely on a value I already typed in)
- reports a high-severity issue only if the server responds with status 200
  AND the negative value appears in the response body
- uses the standard metadata / given request / send request called / if /
  report issue structure

In regex_replace, the pattern must be a double-quoted string and the
replacement must be in backticks.
```

See bchecks/negative-quantity.bcheck for the working output.
