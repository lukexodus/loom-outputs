---
deck: Learning::ctf_07_osint_reconnaissance
tags: [weave, ch03]
status: draft
---

[Ch03 / exiftool: evidential status]  
Q: Three EXIF fields (date, device model, GPS) all agree. Why are they still Unverified?
A: One file is one source, and every field is self-asserted by the device or editor.
Extra: Agreement inside one file is not corroboration; you need a second, independent source.

---

[Ch03 / exiftool: empty output]  
Q: `exiftool` returns no EXIF on your copy. What do you log, and what do you ask next?
A: Log "no EXIF in this copy," then ask how this copy arrived (which platform or pipeline handled it).
Extra: Absence describes the copy in hand, not the photographer's intent.

---

[Ch03 / exiftool: empty-metadata trap]  
Q: Why is "no metadata means someone hid it" the wrong default reading?
A: Default upload and messaging pipelines usually drop fields without anyone choosing to.
Extra: Concealment is a rival hypothesis you must support, not the starting assumption.

---

[Ch03 / exiftool: survival of fields]  
Q: What actually decides whether metadata survives a copy: re-encoding, or something else?
A: Whether the pipeline explicitly drops fields. Re-encoding alone doesn't decide it.
Extra: So you test the copy you have instead of predicting from how it was shared.

---

[Ch03 / exiftool: hash mismatch]  
Q: Two copies of a photo have different hashes. Why is that not evidence of tampering?
A: Re-encoding or field-stripping changes the bytes, so the hashes differ even with no malicious edit.
Extra: A mismatch says only that the bytes differ; compare visible content to judge sameness.

---

[Ch03 / exiftool: timestamp]  
Q: What is an EXIF timestamp, if not "when the photo was taken"?
A: A device clock reading or an editor's choice, i.e. a claim.
Extra: Clocks drift, time zones get misset, and editors can write any value, so it needs an independent dated source.

---

[Ch03 / exiftool: workflow transfer]  
Q: A prompt gives you an image and asks when and where it was taken. What do you do before and while running `exiftool -a -G1 -s`?
A: Hash the file and run exiftool on a copy.
Extra: The hash fixes the evidence state, and the copy protects the only original from accidental change.

---

[Ch03 / exiftool: legal boundary]  
Q: Which exiftool fields make a private person's photo a personal-information problem under RA 10173, and what is the practical rule?
A: GPS coordinates, serial numbers, and owner fields; practise only on fictional or consenting subjects.
Extra: Those fields can identify or locate a real individual, so they are personal information.

---

[Ch03 / reverse search: falsification asymmetry]  
Q: Why can one independent dated appearance falsify "taken during the event," while no result can prove origin?
A: An earlier dated appearance is a positive fact that contradicts the claim; absence only reflects what the engines indexed.
Extra: That is why every ledger row ends with an overturn condition.

---

[Ch03 / reverse search: "original" trap]  
Q: Why is writing "original" because nothing older turned up an error?
A: Not finding an older copy shows the limits of the search index, not that none exists.
Extra: At most, record "earliest found so far" with the engines and date searched.

---

[Ch03 / reverse search: date types]  
Q: What does a search engine's crawl date establish about an image?
A: That the image existed by then, which is an upper bound on creation, not the creation date.
Extra: Crawl date, upload date, and in-image stamp are three different kinds of evidence; never merge them.

---

[Ch03 / reverse search: TinEye]  
Q: Why is TinEye's "Oldest" sort not the creation date?
A: It is the oldest copy TinEye has crawled, and earlier uncrawled copies may exist.
Extra: Treat it as a lead to corroborate on a second engine.

---

[Ch03 / reverse search: popularity vs earliest]  
Q: Your best match is a widely shared post about the claimed event. Is that your earliest appearance?
A: No. The best match is the most popular one, not the earliest. Sort by oldest and keep searching.
Extra: Viral reposts crowd out the earlier appearances that would falsify the claim.

---

[Ch03 / reverse search: caption ordering]  
Q: Why run at least two engines and sort by oldest before reading any caption?
A: A caption on a matching copy repeats the claim you are testing, and different engines index different corpora.
Extra: Reading the caption first anchors you on the claim before you have tested it.

---

[Ch03 / reverse search: flipped image]  
Q: Why also search a mirrored version of the image?
A: Reposts are often flipped, so an unflipped-only search misses them.
Extra: A missed flipped repost could be exactly the earlier appearance that overturns the claim.

---

[Ch03 / reverse search: fingerprint match]  
Q: A candidate has a near-identical fingerprint to your image. What must you do before calling it the same picture?
A: Name one fixed detail that matches, or reject the candidate.
Extra: Similar scenes, crops, and edits produce near matches, so a fingerprint score is a lead and not proof.

---

[Ch03 / reverse search: single appearance]  
Q: You have only one dated appearance of the image. What is the strongest label you can give your conclusion?
A: Inference.
Extra: One appearance is one source; it needs a second independent one before being stated as fact.

---

[Ch03 / reverse search: privacy]  
Q: Your image shows a private person's face. What do you avoid when reverse-searching it?
A: Uploading the uncropped face to a third-party engine.
Extra: Doing so hands that person's identifiable image to an outside service.

---

[Ch03 / geolocation: ledger first]  
Q: Why write the feature ledger before running any search?
A: It records what the image shows before search results can anchor or bias you.
Extra: Features logged first can later serve as independent confirmation of whichever candidate emerges.

---

[Ch03 / geolocation: movable features]  
Q: Plates, car models, and graffiti appear in a photo. How do you use them?
A: As a prior that shifts probabilities, never as a place.
Extra: Movable features travel and change, so they can suggest a region but cannot confirm a location.

---

[Ch03 / geolocation: prior vs test]  
Q: Most plates in the photo carry one city's code. Why is that not enough to name the city?
A: A prior is not a test. The commonest code only tells you where to look first.
Extra: A test must be a fixed feature that could have contradicted the candidate.

---

[Ch03 / geolocation: confirmation]  
Q: Why must a match rest on at least three fixed features you did not use to find the candidate?
A: Features used in the search are guaranteed to match, so only unused ones can test the candidate.
Extra: Add two layers (e.g., street-level and satellite imagery) so a single source's error cannot confirm itself.

---

[Ch03 / geolocation: landmark trap]  
Q: Why can one distinctive landmark mislead you?
A: Chains and city-standard fixtures repeat across many places.
Extra: A second layer of independent features separates the true site from its look-alikes.

---

[Ch03 / geolocation: street-level imagery]  
Q: A street-level view disagrees with your photo. What do you check before rejecting the site?
A: The capture date; then try an older frame.
Extra: Street-level imagery shows the place on its capture date, not as it is today.

---

[Ch03 / geolocation: elimination]  
Q: What must every elimination of a candidate state, and why is "doesn't look right" not enough?
A: A reason tied to a feature (e.g., driving side contradicts it), so the elimination can be checked.
Extra: An unstated reason can't be reviewed or reversed if the candidate later reappears.

---

[Ch03 / geolocation: third-party claims]  
Q: A caption or an AI tool names the location. What label does that claim get?
A: Inference for a caption, Speculation for an AI tool, until the imagery confirms it on two layers.
Extra: Neither source gives you evidence you can inspect yourself.

---

[Ch03 / geolocation: answer form]  
Q: The question asks for a river name, and you've found coordinates. What do you submit?
A: The river name, in exactly the form requested.
Extra: A correct location in the wrong form can still score as wrong.

---

[Ch03 / geolocation: ethics boundary]  
Q: You've found a car plate in the photo. What are you allowed to do with it?
A: Use it as a regional prior only; never trace it to an owner.
Extra: You locate a scene, not a person, so plate-to-owner lookup is out of scope.

---

[Ch03 / geolocation: reproducibility]  
Q: Why record the retrieval time of every page you rely on, and hash the image?
A: Pages and imagery change, so you need a fixed record of what you saw and when.
Extra: A claim you can't re-verify later is weaker than one anchored to a hash and a timestamp.

---

[Ch03 / ledger discipline: transfer]  
Q: What two things must every claim row in the ledger carry beyond the claim itself?
A: A rival hypothesis and an overturn condition.
Extra: These make the claim falsifiable, so you test it instead of defending it.

---

[Ch03 / cross-unit transfer]  
Q: A photo's EXIF says it was taken in Cebu in March 2026, but a reverse search finds the same image dated 2023. How do you rank the two claims?
A: The independent dated 2023 appearance can falsify the EXIF date, and the EXIF claim stays Unverified.
Extra: EXIF is self-asserted by one file, while an earlier dated appearance is external evidence that the date claim has to survive.
