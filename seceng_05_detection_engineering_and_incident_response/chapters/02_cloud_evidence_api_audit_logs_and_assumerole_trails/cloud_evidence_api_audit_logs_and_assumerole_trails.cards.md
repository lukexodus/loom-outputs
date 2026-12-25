---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / API evidence] Why can a cloud audit log record the operation in a TLS-protected request when a passive network sensor cannot?
A: The receiving service decrypts the request, so it can record what was asked.
Extra: The sensor still sees connection metadata, but not the encrypted operation and parameters.

---

Q: [Ch02 / Attribution] A suspicious call is signed with Priya's access key. What has the record established about who sent it?
A: Only that the sender could sign with that credential, not that Priya sent it.
Extra: A copied credential works for whoever holds it.

---

Q: [Ch02 / Client fields] A record's `userAgent` matches your approved backup tool. Why can't this clear the call?
A: The client writes `userAgent`, so it is only a claim.
Extra: An attacker can send the same string as the legitimate tool.

---

Q: [Ch02 / Read evidence] A successful read appears in the trail without the returned content. What can you not conclude from that omission?
A: That the caller received nothing.
Extra: Read-only replies are omitted, so scope the exposure from the request and what it could have returned.

---

Q: [Ch02 / Failed requests] How does an `errorCode` differ in meaning from a permission denial?
A: An error code says why a request failed; denial is only one possible reason.
Extra: Read the code before treating a failure as evidence of blocked access.

---

Q: [Ch02 / Failed requests] A principal gets `AccessDenied` on an attempt to change a policy. Why investigate if nothing changed?
A: The record shows someone tried, and they may try another path.
Extra: A denial limits that request's effect, not the caller's other options.

---

Q: [Ch02 / Policy decisions] A request matches both a narrowly written, recent Allow and a broad, older Deny. What is the result?
A: Denied.
Extra: Any matching Deny wins, regardless of age or specificity.

---

Q: [Ch02 / Policy decisions] A request matches no Allow and no Deny. What is the result?
A: Denied.
Extra: This is the default (implicit) denial; permission requires an applicable Allow.

---

Q: [Ch02 / Identity] What is the key credential difference between an IAM user with an access key and an assumable role?
A: The user's access key is long-term; the role has no long-term credential and issues temporary ones when assumed.
Extra: A role is not a second user with a password.

---

Q: [Ch02 / Role policies] How do a role's trust policy and permission policy differ?
A: Trust controls who may assume it; permission controls what the resulting session may do.
Extra: Permission to act as the role does not by itself let a caller enter it.

---

Q: [Ch02 / Role sessions] After a successful `AssumeRole`, whose permission policies govern calls signed with the returned credential?
A: The assumed role's, not the original caller's.
Extra: Other applicable limits, including explicit denies, can still restrict the session.

---

Q: [Ch02 / Credential type] What extra credential element does a temporary credential require beyond a key ID and secret?
A: A session token.
Extra: Temporary credentials also expire, unlike a long-term key that lasts until deactivated or deleted.

---

Q: [Ch02 / Containment] You disable a compromised user's access key. What happens to role sessions that key already created?
A: They remain usable until expiry or a control that blocks them.
Extra: Disabling the key stops new requests with that key, not sessions already issued from it.

---

Q: [Ch02 / Containment] Which role-side control cuts off suspect sessions without waiting for them to expire?
A: A Deny conditioned on the session's token issue time, covering sessions issued before a cutoff.
Extra: It also hits legitimate older sessions, while sessions issued after the cutoff are unaffected.

---

Q: [Ch02 / Containment order] Why stop credential issuance before revoking existing role sessions by issue time?
A: Otherwise the attacker can obtain a fresh session issued after the cutoff.
Extra: After revoking, verify that old sessions fail and no new suspicious ones appear.

---

Q: [Ch02 / Chain tracing] A suspicious call uses an `ASIA` access key ID. What record should you search for next?
A: The record that issued that key.
Extra: Match the issuer's `responseElements.credentials.accessKeyId` to the suspicious call's `userIdentity.accessKeyId`.

---

Q: [Ch02 / Chain tracing] Why join role sessions on issued access key ID instead of session name?
A: The key ID identifies the issued credential; the caller chooses the session name.
Extra: Different sessions can carry the same name or role ARN.

---

Q: [Ch02 / Chain tracing] The caller on an issuing `AssumeRole` record is itself `AssumedRole`. What should you do?
A: Keep walking back to the record that issued the caller's key.
Extra: This is role chaining, so the current issuer is not yet the chain root.

---

Q: [Ch02 / Missing links] You cannot find the record that issued a temporary key. Why not mark that session as the chain's start?
A: A missing record leaves its origin unknown, not absent.
Extra: Check coverage, account, region, time range and delivery delay.

---

Q: [Ch02 / Cross-account] The target account's `AssumeRole` record lacks the caller's access key. How do you find the caller-side evidence?
A: Search the caller account for the record with the same `sharedEventID`.
Extra: The two accounts hold different views of one request.

---

Q: [Ch02 / Deduplication] Two copies of a cross-account event are merged, but one lacks the caller key. What must the merge preserve?
A: The caller key from the fuller record.
Extra: Letting a sparse copy overwrite it silently breaks the chain.

---

Q: [Ch02 / Scoping] You have traced a suspicious session back to its root credential. Why walk the chain forward before containment?
A: To find the descendant sessions that may also need blocking.
Extra: Backward tracing explains one path; forward tracing finds its branches.

---

Q: [Ch02 / Scoping] Why is "we found the chain root" not the same as "we identified the intruder"?
A: The root is a credential, and possession does not establish a person.
Extra: Attribution needs evidence about who held or used that credential.

---

Q: [Ch02 / Instance credentials] The metadata service is reachable only locally. Why does that not confine stolen instance-role credentials to the server?
A: Once read, the credentials can be copied and used to call cloud APIs from elsewhere.
Extra: Other policy or network conditions may still restrict where calls are accepted.

---

Q: [Ch02 / Host investigation] A process reads the instance metadata service. What host context helps decide whether this is suspicious?
A: Which process made the read and its ancestry.
Extra: Metadata reads are normal for legitimate workloads.

---

Q: [Ch02 / Host-cloud join] An EC2 instance-role record shows session name `i-...`. What does it let you pivot to?
A: That instance's host evidence.
Extra: EC2 sets the instance ID as this session name; in a general `AssumeRole`, the name is caller-chosen.

---

Q: [Ch02 / Source address] An instance credential is used from the instance's expected address. Why is compromise still possible?
A: An attacker can send requests from or through the server.
Extra: Source rules detect some off-instance use, not every malicious use.

---

Q: [Ch02 / IMDSv2] An attacker can run commands on an instance that requires IMDSv2. Can IMDSv2 alone stop them obtaining role credentials?
A: No. They can generally perform the token request and then read the credentials.
Extra: IMDSv2 narrows request-forwarding theft paths, not command execution by an attacker with metadata access.

---

Q: [Ch02 / Server containment] You terminate a compromised instance after its role credentials were copied. What risk remains?
A: The copied credentials may still work elsewhere until they expire or are revoked.
Extra: Removing the host and revoking the credential are separate actions.

---

Q: [Ch02 / Behavior labels] A stolen identity lists roles, then attaches an administrator policy to itself. What changes between the two activities?
A: Discovery changes what it knows; escalation changes what it can do.
Extra: Confirm success from `errorCode` and the target from request parameters.

---

Q: [Ch02 / Behavior labels] A compromised admin creates an access key for another user. Why is this a persistence concern?
A: It can provide a separate route back after the original credential is blocked.
Extra: One call may also be escalation if the other user has greater permissions.

---

Q: [Ch02 / Visibility] How does logging interference differ from persistence in what it changes?
A: Logging interference changes what defenders can see; persistence changes how or how long access continues.
Extra: Stopping a trail and creating a new credential require different recovery actions.

---

Q: [Ch02 / Secrets] Why should a successful secret-value `Get` be assessed differently from ordinary resource discovery?
A: It can hand the caller credential material that enables further access.
Extra: The operation's prefix does not tell you the sensitivity of its result.

---

Q: [Ch02 / Detection limits] A rule alerts only on bursts of discovery calls. How can broad discovery evade it without going slowly?
A: One call that returns a large inventory can reveal it all.
Extra: Request volume is not the same as information volume.

---

Q: [Ch02 / Intent] A call creates a new access key. Why is its persistence label insufficient to declare an attack?
A: The label describes its effect, while routine administration can have the same effect.
Extra: Check caller, address, baseline and surrounding calls.

---

Q: [Ch02 / Event classes] In CloudTrail, how does listing buckets differ from reading an object inside one?
A: Listing buckets is a management event; reading an object is a data event.
Extra: Data events must be selected in advance, so default management logging does not capture the object read.

---

Q: [Ch02 / Coverage] Object-level logging was off during a suspected download. What should you report if no object-read record exists?
A: The trail cannot establish whether the object was read.
Extra: Enabling data events now does not reconstruct the earlier activity; look for other evidence.

---

Q: [Ch02 / Timelines] Which timestamp should order cloud actions: event time or ingestion time?
A: Event time.
Extra: It marks request completion, so overlapping requests may still have started in a different order.

---

Q: [Ch02 / Delayed evidence] Why can a sequence rule windowed on arrival time miss two actions that occurred close together?
A: Different delivery delays can place their records outside the window or reverse their order.
Extra: Correlate by event time and allow for late records.

---

Q: [Ch02 / Baselines] You enable many new data events but have no expected-behavior baseline. Why might detection precision fall?
A: More unfamiliar but legitimate activity can become false alerts.
Extra: Useful collection needs known fields, reliable joins and a basis for judging what is unusual.

---

Q: [Ch02 / Transfer] You block the attacker's source address, but their credential remains valid. What can they do next?
A: Use the credential from another permitted address.
Extra: Address blocking restricts one origin; it does not revoke identity access.
