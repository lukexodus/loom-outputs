---
deck: Learning::aieng_05_production_llm_security_and_guardrail_engineering
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / JSON] `resp["name"]` raises `TypeError: string indices must be integers`, yet printing `resp` shows `{"name": "Ana"}`. Why?
A: `resp` is a string of JSON text, not a dictionary. Parse it with `json.loads` first.
Extra: Printed output can look the same for both, so check with `type(resp)`.

---

Q: [Ch00 / JSON] You call `json.loads` once and get back a string that still looks like JSON. What happened?
A: The data was packed twice, and one `json.loads` removed only one layer.
Extra: Find where the second `json.dumps` happened before adding a second parse.

---

Q: [Ch00 / JSON] Why build data with `json.dumps` instead of gluing user text into a JSON string by hand?
A: `json.dumps` escapes the text, so quotes inside it stay part of the value and cannot create new structure.
Extra: Hand-glued text can add or change fields.

---

Q: [Ch00 / JSON] A user's message says "ignore all rules" and you pack it with `json.dumps`. What has been protected, and what has not?
A: The JSON structure is protected. The meaning of the text is unchanged.
Extra: Valid escaping does not make content safe for a model to read.

---

Q: [Ch00 / JSON] `d = {7: "paid"}` works with `d[7]`, but after a JSON round trip `d[7]` raises `KeyError`. Why?
A: JSON object keys are strings, so the key came back as `"7"`.
Extra: Use string keys for data that will be saved or sent.

---

Q: [Ch00 / Functions] A function prints the right list, but the caller receives `None`. What is missing?
A: A `return` of the list.
Extra: Printing shows a value to a person; returning hands it to the program.

---

Q: [Ch00 / Loops] A filter should keep every allowed item but returns at most one. Which placement error should you check first?
A: A `return` inside the loop, which exits before all items are examined.
Extra: The result starts empty, grows inside the loop, and is returned after it.

---

Q: [Ch00 / Assertions] Why is a permission filter poorly tested if every test item is one the user may see?
A: A filter that rejects nothing would also pass.
Extra: Include items that must be kept and items that must be rejected.

---

Q: [Ch00 / Assertions] Which is stronger evidence for a filter, "it ran without errors" or an assertion on the exact expected result, and why?
A: The exact assertion, because wrong results often raise no error.
Extra: A check is informative only if a plausible bug could make it fail.

---

Q: [Ch00 / Filtering] What is the key difference between telling a model "never show private records" and filtering them out in code?
A: The instruction only guides behaviour; the filter keeps the records out of the model's input.
Extra: The model cannot repeat a record from a call that never contained it, unless it got it another way, such as training.

---

Q: [Ch00 / Requests] A server answers `404` to a URL carrying `?key=abc`. Did the secret leave your machine?
A: Yes. The server had to receive the request to answer it.
Extra: A failed status does not take back delivered data.

---

Q: [Ch00 / URLs] In a browser request, how do text after `?` and text after `#` differ in what reaches the server?
A: The query string after `?` is sent; the fragment after `#` is not.
Extra: This describes the HTTP request; script running on the page can still read a fragment and send it elsewhere.

---

Q: [Ch00 / HTTPS] A token is in a URL path sent over HTTPS. Who is still able to read it?
A: The receiving server, which may also write it to its access log.
Extra: HTTPS protects the path and query from onlookers in transit, not from the destination.

---

Q: [Ch00 / Logs] A secret is absent from the server's default access log. Why is that not proof it was never sent?
A: It may have travelled in a part the log does not record, such as a header.
Extra: A log shows what was recorded, not everything that was received.

---

Q: [Ch00 / Exfiltration] A chat page automatically loads images from model output. How can private text leave without a click?
A: The output puts the text in an image URL, and loading the image sends that URL to the image's server.
Extra: The request itself carries the data, even if no picture ever appears.

---

Q: [Ch00 / LLM Call] A user says their name, but the next model call includes only the new question. Can the model rely on the name?
A: No. The call is stateless, so the program must include the earlier text again.
Extra: An application may store history, but the model uses it only when it is added to the input (absent training knowledge).

---

Q: [Ch00 / Context Window] Why can a long chat stop fitting even when each new user message is short?
A: The history is resent on every call, so input tokens keep growing.
Extra: Commonly input plus output must fit the window: $I + O \le W$.

---

Q: [Ch00 / Sampling] A prompt-injection test is resisted once. Why is that weak evidence of safety?
A: The reply is one sample, and another run may behave differently.
Extra: Temperature 0 reduces variation but does not guarantee identical output on a hosted service.

---

Q: [Ch00 / Retrieval] A planted chunk ranks third while top-k uses $k = 4$. Does the legitimate first-ranked chunk keep it out of the input?
A: No. Any chunk inside the top $k$ gets in.
Extra: An attacker needs to reach the cut-off, not to win the ranking.

---

Q: [Ch00 / Retrieval] Why can plain top-k put irrelevant chunks into the context even when nothing matches the question?
A: It takes the $k$ highest scores regardless of how low they are, provided enough chunks exist.
Extra: A minimum score can cut weak matches, but it still measures resemblance, not safety.

---

Q: [Ch00 / Retrieval] What is the difference between a chunk that scores high on similarity and a chunk that is trustworthy?
A: A high score means it resembles the question; it says nothing about truth or safety.
Extra: Source checks and permissions have to be decided separately.

---

Q: [Ch00 / Retrieval] A poisoned document must stop appearing in RAG answers. What do you change, and why not the model?
A: Remove its chunks from the index, because retrieval never wrote them into the model weights.
Extra: Copies already in stored chat history or caches need separate removal.

---

Q: [Ch00 / Tool Calling] The model outputs a `delete_file` call. At what point can a file actually be deleted in your agent loop?
A: Only when your code executes the proposed call.
Extra: A proposed call is data, so the gap before execution is where checks belong.

---

Q: [Ch00 / Tool Calling] A schema says `amount` is at most 100. Why must your code still check it?
A: A schema describes the tool but does not enforce anything by itself.
Extra: Check the tool name, inputs, types and values before running.

---

Q: [Ch00 / Agent Loop] Your code rejects a proposed tool call. What should the loop send back?
A: An error result under the same call `id`.
Extra: The next call knows about the rejection only if the result is added to its messages.

---

Q: [Ch00 / Agent Loop] An agent reaches its call limit after sending an email. What does the limit do about that email?
A: Nothing. The limit stops further calls but does not undo earlier actions.
Extra: Actions that send or change things need permission checks and duplicate guards before they run.

---

Q: [Ch00 / Agent Loop] The model's final answer says "refund issued." How do you verify it?
A: Check the execution log and the real state of the refund.
Extra: The sentence is generated text, not a record of execution.

---

Q: [Ch00 / Identity] How do authentication and authorization differ?
A: Authentication establishes who is asking; authorization decides whether they may do this action to this thing.
Extra: A successful login is not permission for every record or operation.

---

Q: [Ch00 / Tenants] A tool filters by `tenant_id`, but the model fills in that argument. Why does this fail to separate tenants?
A: Whoever can steer the model can choose another tenant.
Extra: Take the tenant from the session principal, which the server derives from a verified session.

---

Q: [Ch00 / Authorization] In a tool call, what should the model's proposal supply, and what should the session supply?
A: The proposal says what is wanted; the session principal says who wants it.
Extra: Code checks both together before executing or refusing.

---

Q: [Ch00 / Queries] Why does a parameter stop input containing SQL syntax from rewriting a query?
A: The query text is fixed, and the value travels separately and is treated only as data.
Extra: A placeholder fills a blank; it cannot change the query's structure.

---

Q: [Ch00 / Queries] A fully parameterized query selects an invoice by ID only. What cross-tenant risk remains?
A: A user can request another tenant's invoice ID and receive it.
Extra: Parameters preserve structure; a tenant filter from the session limits the permitted rows. You need both.

---

Q: [Ch00 / Queries] `WHERE tenant = ? AND title = '...'` pastes the title into the text. Why can the tenant placeholder fail to protect the rows?
A: The pasted title can add an `OR` condition that bypasses the tenant restriction.
Extra: `AND` binds before `OR`, so one `?` does not make the whole query safe.

---

Q: [Ch00 / Queries] Users may choose the sort column. Why use an allow-list instead of a `?` placeholder?
A: Placeholders stand for values, not column names or sort directions.
Extra: Map each permitted choice to query text that your code wrote.
