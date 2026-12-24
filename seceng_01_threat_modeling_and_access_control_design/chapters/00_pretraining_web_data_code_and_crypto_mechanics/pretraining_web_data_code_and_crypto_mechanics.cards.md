---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / HTTP] A request arrives over TLS with well-formed JSON containing `"role": "admin"`. What has this established about the sender's role?
A: Nothing. It is only the sender's claim.
Extra: TLS protects data in transit and parsing checks its structure; neither makes the content true.

---

Q: [Ch00 / HTTP] The app's form refuses amounts over 500. Why must the server check the limit again?
A: Any program can write a request without using the form.
Extra: A client-side check helps honest users but does not constrain a hostile sender.

---

Q: [Ch00 / TLS Endpoints] A work laptop trusts the company's inspection system, where its TLS connection ends. Can that system read a password sent to an outside site?
A: Yes. It is one of the TLS endpoints.
Extra: "Private between endpoints" does not mean private all the way to the server you had in mind.

---

Q: [Ch00 / TLS Certificates] You click past a certificate warning. Why might the encrypted connection still expose your data?
A: The other endpoint may be an impostor.
Extra: Encryption to the wrong party protects nothing from that party.

---

Q: [Ch00 / TLS Limits] A network observer cannot read an HTTPS response. Can they still learn roughly how large it is?
A: Yes.
Extra: TLS also leaves addresses, timing and often the host name visible.

---

Q: [Ch00 / Client Certificates] A client presents a valid client certificate. What must the server still decide?
A: Whether this client may perform the requested action.
Extra: Identifying a caller and authorizing an action are separate checks.

---

Q: [Ch00 / Sessions] Why must a session ID be random rather than sequential?
A: Someone who guesses a live ID may be treated as its owner.
Extra: The ID is a label pointing to the server's record, and presenting it is what selects that record.

---

Q: [Ch00 / Sessions] Logout removes the cookie from the browser but leaves the server record live. What can someone holding a copied ID do?
A: Keep using the session.
Extra: Logout must invalidate the server's record, not only clear the browser's copy.

---

Q: [Ch00 / Cookie Attributes] A cookie is marked `Secure` but not `HttpOnly`. Can a script on a permitted page read it?
A: Yes.
Extra: `Secure` limits transport to TLS; `HttpOnly` is what blocks script reading.

---

Q: [Ch00 / Cookie Scope] `app.example.com` sets a cookie with no `Domain` attribute. Will the browser send it to `api.app.example.com`?
A: No. It goes only to `app.example.com`.
Extra: Adding `Domain=app.example.com` would widen it to include subdomains.

---

Q: [Ch00 / Cookie Limits] An attacker puts a stolen session ID into their own program. Does the cookie's `SameSite=Strict` setting stop them?
A: No.
Extra: Cookie attributes instruct browsers; they do not restrain a program that already holds the value.

---

Q: [Ch00 / Sessions] A session lookup succeeds and identifies user 42, who asks to delete invoice 7. What must happen next?
A: Check that user 42 may delete that invoice.
Extra: A live session answers who is asking, not what they may do.

---

Q: [Ch00 / Origin vs Site] How do `https://app.example.com` and `https://blog.example.com` relate in terms of origin and site?
A: Different origins, same site.
Extra: The hosts differ, but the scheme and registrable domain match.

---

Q: [Ch00 / CSRF] Why can `SameSite=Strict` fail to stop a forged request from a compromised sibling subdomain?
A: The sibling is same-site, so the cookie is still sent.
Extra: `SameSite` draws its boundary at the site, which is wider than the origin.

---

Q: [Ch00 / SOP] A hostile page sends a credentialed POST but the browser blocks it from reading the reply. Can you conclude nothing changed?
A: No. The write may already have happened.
Extra: Limiting cross-origin reading is different from preventing sending.

---

Q: [Ch00 / CSRF Tokens] Why can a hostile cross-origin page not simply include the correct CSRF token?
A: It cannot read your page to learn the token.
Extra: This depends on an unpredictable token, tied to the session, that the server checks.

---

Q: [Ch00 / CSRF vs XSS] In CSRF the victim's browser is made to send a request. What extra power does XSS give the attacker?
A: Their code runs as your origin.
Extra: That code can read page data, including CSRF tokens, and then send requests.

---

Q: [Ch00 / XSS] Why does `HttpOnly` not make XSS harmless?
A: The injected script can act through the session without reading the ID.
Extra: The browser still attaches the cookie to the script's requests.

---

Q: [Ch00 / CORS] An API's CORS policy allows only your front end. What does that policy do to stop a command-line program calling the API?
A: Nothing.
Extra: CORS is enforced by browsers, so the server must authenticate and authorize every caller.

---

Q: [Ch00 / CORS] A server copies any incoming `Origin` into its allow header and permits credentials. What can a hostile page do when the victim's cookie is sent?
A: Read the responses to its credentialed requests.
Extra: Whether the cookie is sent still depends on the cookie rules, including `SameSite` and browser cookie blocking.

---

Q: [Ch00 / Decision Order] An admin `"allow"` rule appears above the suspended-user `"deny"` rule. What happens to a suspended admin?
A: They are allowed.
Extra: The function returns at the first match, so blocking rules go above every `"allow"`.

---

Q: [Ch00 / Fail Closed] `user.get("org") == doc.get("org")` is the allow condition. What happens when both keys are missing?
A: It is true, because `None == None`, so access is allowed.
Extra: Require the values to be present before comparing them.

---

Q: [Ch00 / Fail Closed] A function denies inside a loop over required items and allows after it. What does an empty list produce without another guard?
A: `"allow"`.
Extra: No iteration means no denial, so handle the empty case before the loop.

---

Q: [Ch00 / Python Membership] Why does `"adm" in ("admin")` return `True`?
A: `("admin")` is a string, so `in` tests for a substring.
Extra: `{"admin"}` is a set and matches only whole members.

---

Q: [Ch00 / Caller Checks] `decide()` returns `"deny"`. What happens at `if decide(user, doc):`?
A: The branch runs.
Extra: `"deny"` is a non-empty string and therefore truthy; compare with `== "allow"`.

---

Q: [Ch00 / Unknown Keys] A role-to-actions lookup receives an unknown role. What should the fallback in `PERMS.get(role, ...)` be?
A: An empty set, `set()`.
Extra: Unknown input should land on no permissions.

---

Q: [Ch00 / SQL Authorization] `SELECT * FROM invoices WHERE id = ?` uses a parameter correctly. Why can it still leak another organisation's invoice?
A: It never restricts rows to those the requester may see.
Extra: Parameters stop values becoming SQL; they do not supply permission rules.

---

Q: [Ch00 / SQL Authorization] A request includes `org_id=12`. Where should the server get the organisation it uses for the permission check?
A: From its own record of the authenticated user.
Extra: A sender-chosen number is a claim, not proof of membership.

---

Q: [Ch00 / SQL Logic] Which rows escape the organisation filter in `WHERE org_id = ? AND status = 'open' OR status = 'overdue'`?
A: Overdue rows from every organisation.
Extra: `AND` binds first; put parentheses around the two status conditions.

---

Q: [Ch00 / SQL Parameters] A sender may choose the sort column. Why is a `?` parameter not the solution?
A: Parameters supply values, not column names.
Extra: Map the sender's choice to a fixed list of column names that you wrote.

---

Q: [Ch00 / SQL Joins] A customer with no orders is missing from a customer-order report. What property of a plain `JOIN` explains this?
A: It returns only matching pairs.
Extra: A `LEFT JOIN` from customers keeps unmatched customers.

---

Q: [Ch00 / Python SQL] With `sqlite3`, `execute(q, (user_id))` works for `"7"` but fails for `"42"` with one `?`. Why?
A: `(user_id)` is just a string, so each character is treated as a separate value.
Extra: Use the one-item tuple `(user_id,)`.

---

Q: [Ch00 / Access Testing] Why should an access test try to fetch another organisation's row?
A: Tests using only your own rows can miss an absent permission filter.
Extra: The test must show that the forbidden case is refused, not only that the permitted case works.

---

Q: [Ch00 / Encoding] A token's payload is Base64url text that looks scrambled. Can a person without any key read it?
A: Yes.
Extra: Encoding is a reversible rewriting, not encryption.

---

Q: [Ch00 / Hashes] An attacker can replace both a download and the SHA-256 hash published beside it. Why does a matching hash prove little?
A: The attacker can compute a new hash without any key.
Extra: A hash obtained through a separate trusted channel can still detect the replacement.

---

Q: [Ch00 / MACs] A service receives the MAC key only so it can verify messages. Can it also forge them?
A: Yes.
Extra: Verifying a MAC means computing it with the same secret used to create it.

---

Q: [Ch00 / MAC vs Signature] Many services must verify messages but must not be able to create them. Which mechanism fits?
A: A digital signature.
Extra: Verifiers get only the public key; the private signing key stays with the issuer.

---

Q: [Ch00 / Bearer Tokens] An attacker copies a signed bearer token without altering it. Why can it still be accepted?
A: The signature remains valid, and possession is enough to use it.
Extra: It works until it expires or is cancelled, subject to the server's other checks.

---

Q: [Ch00 / State Guards] A reset code has expired but its stored state still says `issued`. What must reject it when it arrives?
A: A guard that checks the expiry time.
Extra: Passing time does not update a stored row by itself.

---

Q: [Ch00 / Replay] A signed one-time command is sent a second time with a valid signature. What should cause rejection?
A: The stored state records that it was already used.
Extra: A signature shows origin and integrity, not freshness.

---

Q: [Ch00 / Concurrency] Two requests both see a coupon as `unused` before either marks it `used`. What property is missing?
A: Checking and changing the state as one atomic step.
Extra: A conditional update on `state = 'unused'` can do this if the caller confirms that a row changed.

---

Q: [Ch00 / State Machines] Why is a diagram of the successful login path insufficient for showing that a protocol is secure?
A: It does not show what is refused.
Extra: Check late, repeated, out-of-order and simultaneous arrivals.
