---
deck: Learning::ctf_01_bytes_encodings_file_formats
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / RLE vs LZ77] Why does RLE *grow* a file that has few runs?  
A: Each run costs a fixed 2 bytes (count, byte), so a run of length 1 doubles its size.  
Extra: RLE only pays off when average run length exceeds 2; worst case is about 2× growth.

---

Q: [Ch3 / RLE vs LZ77] A file repeats the substring `GET /index.html` many times but has almost no runs of identical bytes. Which of RLE or LZ77 shrinks it, and why?  
A: LZ77 shrinks it and RLE does not. LZ77 encodes a repeated substring as one (length, distance) token, while RLE sees only length-1 runs.  
Extra: Redundancy comes in two kinds, runs and repeated substrings, and RLE catches only the first.

---

Q: [Ch3 / LZ77 mechanics] In an LZ77 token (length, distance), what point is the distance measured from?  
A: From the write cursor, counting back into already-output bytes.  
Extra: Counting from the start of the buffer gives wrong copies; the decoder only has the bytes behind its cursor.

---

Q: [Ch3 / LZ77 mechanics] What does `length > distance` imply about how the decoder must copy?  
A: It must copy byte by byte, because the copy reads bytes it has just written.  
Extra: A block `memcpy` would read bytes that do not exist yet, so the overlap case needs the sequential loop.

---

Q: [Ch3 / LZ77 mechanics] Decode the token (length=6, distance=2) after the output `ab`. What is the result?  
A: `abababab`  
Extra: Copy 1 re-reads `a`, copy 2 re-reads `b`, and from then on it reads bytes the copy itself produced.

---

Q: [Ch3 / RLE vs LZ77] In what sense is RLE a special case of LZ77?  
A: A run is an LZ77 copy with distance 1: repeat the previous byte `length` times.  
Extra: It is also the overlap case (`length > distance`), which is why runs fit the byte-by-byte copy rule.

---

Q: [Ch3 / Compression vs entropy] Why does well-compressed data show byte entropy near 8 bits?  
A: Removing redundancy flattens the byte histogram, and a flat histogram has maximal entropy.  
Extra: Entropy measures predictability from byte frequencies; once the predictable structure is gone, little is left.

---

Q: [Ch3 / Refuted claims] "Compression always shrinks data." What counter-evidence did we see?  
A: Running RLE on zlib output made it 1.99× larger.  
Extra: Compressed data has almost no runs, so RLE pays its 2-byte-per-run cost with nothing to save.

---

Q: [Ch3 / Compressed vs random] Entropy near 8 is seen in both compressed and random data. What property still separates them?  
A: Compressed data round-trips through a decoder to structured output, and random data does not.  
Extra: The distinguishing test is a successful decode with a valid result, not a statistic.

---

Q: [Ch3 / DEFLATE] What two stages make up DEFLATE, and which formats build on it?  
A: LZ77 followed by Huffman entropy coding. gzip and zlib both wrap DEFLATE.  
Extra: LZ77 removes repeated substrings, and entropy coding shortens the frequent symbols that remain.

---

Q: [Ch3 / Hand vs tool] Why do the RLE/LZ77 exercises by hand *first* and use a tool second?  
A: Hand work fixes the conventions (pair order, distance semantics) that a tool then applies at scale.  
Extra: If you skip the hand pass, you cannot tell a tool's convention from a bug.

---

Q: [Ch3 / Unknown pair format] You must infer an unknown (count, byte) format from evidence. How many hypotheses do you test at most, and what are they?  
A: Four: 2 orders (count-byte vs byte-count) × 2 off-by-one choices (count vs count−1).  
Extra: A small, enumerable hypothesis space turns guessing into a quick elimination.

---

Q: [Ch3 / gzip triage] A blob starts `1f 8b 08`. Which header byte do you read first, and why?  
A: FLG (byte 3), because its bits decide whether optional fields sit between the header and the body.  
Extra: Bytes 0–2 only tell you it is gzip with DEFLATE; FLG tells you where the body begins.

---

Q: [Ch3 / gzip header] FLG bits 1–4 are set. In what order do you walk the optional fields to find the DEFLATE body?  
A: EXTRA, NAME, COMMENT, HCRC.  
Extra: Getting the order wrong makes you start the body at the wrong offset and decode garbage.

---

Q: [Ch3 / gzip header] FLG has bit 5, 6 or 7 set. What do you do?  
A: Stop and re-triage; this is not a normal gzip member.  
Extra: Those bits are reserved, so a set bit means the file is damaged, nonstandard, or not what you assumed.

---

Q: [Ch3 / gzip trailer] Where do the CRC32 and ISIZE sit in a gzip member, and in what byte order?  
A: In the last 8 bytes, CRC32 then ISIZE, both little-endian.  
Extra: Parsing with `'>II'` gives plausible but wrong numbers, because the `<` in `struct` is little-endian.

---

Q: [Ch3 / gzip anatomy] What does the CRC32 in the gzip trailer cover?  
A: The uncompressed data.  
Extra: It verifies the decoded output, not the compressed bytes, so you can only check it after inflating.

---

Q: [Ch3 / gzip anatomy] Where is the original filename stored in a gzip file?  
A: In the header's NAME field (when FLG says it is present), never in the DEFLATE body.  
Extra: gzip compresses one stream; the filename is metadata beside the body, and not part of what is compressed.

---

Q: [Ch3 / gzip triage] The gzip trailer does not match the decoded data. What do you check before drawing any other conclusion?  
A: Truncation, appended bytes, and multiple members; then run `gzip -t`.  
Extra: With several members or trailing junk, the last 8 bytes are not the trailer of the stream you decoded.

---

Q: [Ch3 / gzip triage] `gzip -t` fails on a file starting `1f 8b 08`. Why is "so it isn't gzip" wrong?  
A: The header decides the type and the trailer checks the contents, so a failing check means damage or extras, not a different format.  
Extra: Treat the failure as evidence to investigate, not as a reclassification.

---

Q: [Ch3 / zlib vs gzip] How does a zlib frame differ structurally from gzip?  
A: zlib has a 2-byte header (`78 01`, `78 5e`, `78 9c` or `78 da`, seen for levels 1, 2, 6 and 9) and a 4-byte big-endian Adler-32 trailer; gzip has a 10-byte header and an 8-byte little-endian trailer.  
Extra: The two wrappers share a DEFLATE body but differ in checksum, size and byte order.

---

Q: [Ch3 / Frame signatures] Match each to its signature: bz2, xz, zstd.  
A: bz2 is `BZh`, xz is `FD 37 7A 58 5A 00`, and zstd is `28 B5 2F FD`.  
Extra: Add these rows to the signature table alongside `1F 8B 08` for gzip.

---

Q: [Ch3 / Raw DEFLATE] A blob has no signature at all and may be raw DEFLATE. How do you attempt decompression in Python's `zlib`?  
A: Use `zlib.decompressobj(wbits=-15)` (negative wbits means no header or trailer).  
Extra: `wbits=47` auto-detects zlib and gzip only, so it fails on raw DEFLATE.

---

Q: [Ch3 / Frame triage] Why does `file` report something odd like "OpenPGP Secret Key" for a header-less blob?  
A: With no signature, `file` guesses from a single leading byte (e.g. `0xc5`) that happens to match another format.  
Extra: `file` output is evidence, not truth, so a false label is expected on unframed data.

---

Q: [Ch3 / Frame triage] You try the wrong decoder on a blob. How does the error text help you?  
A: Each decoder fails at its own header check, so the message names which layer is missing or wrong.  
Extra: Treat a failed decode as a probe of the format, not a dead end.

---

Q: [Ch3 / Frame triage] A 64-byte blob "decompresses" without error. Why must you still validate the output?  
A: Short blobs can decode by accident; 103 of 20,000 random 64-byte blobs did.  
Extra: Check that the output is structured and passes its checksum before trusting a decode.

---

Q: [Ch3 / Entropy limits] A blob is flat at entropy 7.99+, is large, and every decoder fails. What do you do?  
A: Stop and re-triage: it is probably encrypted or random, or an unknown format, and not a missed compression frame.  
Extra: Entropy near 8 cannot tell compressed from random, so a failed decode is the discriminating signal.

---

Q: [Ch3 / Entropy limits] Why can't you trust the entropy score on a 308-byte xz file (scored 7.11)?  
A: Small inputs give a noisy, underestimated entropy because there are too few bytes to fill a 256-bin histogram.  
Extra: The gzip example, 283 bytes at 6.20, showed the same effect; near-8 readings need a large input.

---

Q: [Ch3 / Archive vs compressor] What is the difference between an archive and a compressor, and what does `tar.gz` contain?  
A: An archive bundles files; a compressor shrinks one stream. `tar.gz` is both, with tar as the inner layer and gzip as the outer.  
Extra: They are separate layers, so you must identify each one separately.

---

Q: [Ch3 / tar anatomy] A file has no known signature at offset 0. Where do you look next for tar?  
A: Offset 257, for `75 73 74 61 72` (`ustar`).  
Extra: tar's header starts with the filename, so the magic sits inside the first 512-byte block, not at the start.

---

Q: [Ch3 / tar anatomy] After `ustar`, how do you tell POSIX from GNU tar?  
A: POSIX continues `00 30 30`, GNU continues `20 20 00`.  
Extra: Anchor on the five `ustar` bytes only, since the dialect bytes vary.

---

Q: [Ch3 / Peeling order] Why must you peel outermost-first?  
A: The outer layer transformed the bytes, so the inner signature is hidden until you remove exactly that outer layer.  
Extra: After each removal, re-identify before continuing; skipping that step is how you misread the next layer.

---

Q: [Ch3 / Peeling order] You peeled a gzip layer. How can the gzip trailer help verify the next layer?  
A: ISIZE predicts the size of the decompressed data, which is the next layer, so compare it to the actual output length.  
Extra: It is a free consistency check, but only on a single-member file.

---

Q: [Ch3 / Archive overhead] Why does nesting tar inside tar make a file bigger?  
A: Each wrapper adds its own header, padding and end blocks, and tar does no compression.  
Extra: Size growth from an archive layer is not evidence of compression failure.

---

Q: [Ch3 / ar vs tar] How do you tell an `ar` archive from a tar file by its bytes?  
A: `ar` starts with `!<arch>\n` at offset 0; tar has `ustar` at offset 257.  
Extra: `ar` is a different container, not a tar dialect, so tar tools will not read it.

---

Q: [Ch3 / Transfer] You get `blob.bin` with no extension. The first bytes are `78 9c`, and decoding gives data that begins `ustar` at offset 257. What are the layers, outermost first, and what do you run on each?  
A: zlib, then tar. Inflate with zlib first, then list or extract the tar.  
Extra: Identify, remove one layer, and re-identify; here the signatures at two different offsets show each layer in turn.
