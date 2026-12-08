---
deck: Learning::ctf_11_embedded_hardware_iot
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Where Firmware Comes From] What determines how expensive a given firmware acquisition channel is to use?
A: How deliberately the vendor restricted that channel.
Extra: Looser-built barriers cost less to pass, so open portals are cheap and encrypted or closed update paths push cost toward hardware.

---

Q: [Ch03 / Where Firmware Comes From] Why do you triage acquisition in ascending cost order (portal, then update capture, then flash dump) instead of starting with the flash chip?
A: The cheaper channels often yield the same image at a fraction of the effort, so escalating only on failure minimizes total cost.
Extra: Each stage is also timeboxed (about 10 min for the portal, 30–45 min for capture) so a dead end can't consume the budget.

---

Q: [Ch03 / Where Firmware Comes From] Contrast: when is a physical flash dump the correct first move, as opposed to wasted effort?
A: When the vendor never published the image AND the update channel is closed or encrypted beyond cheap capture.
Extra: Both conditions must hold. If either cheaper channel is still open, the dump is premature.

---

Q: [Ch03 / Where Firmware Comes From] Why is "firmware always requires desoldering the flash chip" false?
A: Many targets have no-hardware acquisition paths, such as free vendor-portal downloads or intentionally vulnerable projects that ship images openly.
Extra: DVRF and IoTGoat distribute firmware directly, and published router research routinely starts from vendor-portal images.

---

Q: [Ch03 / Where Firmware Comes From] Transfer: you're handed an unfamiliar IoT camera with no known image. You've spent 10 minutes on the vendor portal and found nothing. What do you do next, and when do you move on to hardware?
A: Try update-channel capture (timeboxed to roughly 30–45 min), and re-scope toward a physical dump only once both the portal and capture are exhausted or structurally unavailable.
Extra: "Structurally unavailable" means, for example, an encrypted or offline update path, not merely that the first attempt failed.

---

Q: [Ch03 / Carving Partitions] Before typing `dd` for a partition, what should you compute from an offset table, and why?
A: `length = next_start − start`, in a single unit.
Extra: Mixing hex and decimal, or bytes and blocks, is the most common source of wrong-size carves, so settle the unit first.

---

Q: [Ch03 / Carving Partitions] Why does pasting a decimal byte offset into plain `dd skip=` produce a wrong or empty carve?
A: Plain `dd` reads `skip=` and `count=` as blocks (default 512 bytes), so the offset is multiplied by the block size.
Extra: With `iflag=skip_bytes,count_bytes` the same numbers are read as bytes.

---

Q: [Ch03 / Carving Partitions] Transfer: a partition starts at 0x40000 and the next signature is at 0x200000. Write the `dd` that carves it using byte semantics.
A: `dd if=fw.bin of=p.bin skip=262144 count=1835008 iflag=skip_bytes,count_bytes`
Extra: Length is 0x200000 − 0x40000 = 0x1C0000 = 1,835,008 bytes. The hex and decimal columns are the same number, so convert once and stay in that unit.

---

Q: [Ch03 / Carving Partitions] Your carved file is smaller than the length you computed. What do you suspect first?
A: The block-size semantics of `skip=`/`count=`.
Extra: A size mismatch is more often a unit error in the command than a bad offset table.

---

Q: [Ch03 / Carving Partitions] `file` reports `data` or `empty` on a carved piece. What is the quickest diagnostic?
A: Compare the first 16 bytes at the intended offset with `xxd -s OFFSET -l 16`.
Extra: This shows whether you landed on a real header or in padding or the wrong region, before you blame the tool.

---

Q: [Ch03 / Carving Partitions] Why is the next signature only an upper bound on a piece's size, not proof of where it ends?
A: Padding or unrelated data can sit between the end of a piece and the next recognizable header.
Extra: Cross-check the measured boundary against any size the header reports, and look at the bytes in between instead of trusting either alone.

---

Q: [Ch03 / Carving Partitions] Why is a short signature hit not proof of a real partition?
A: Short byte patterns occur by chance in compressed or random data, so a hit needs corroboration from size or header structure.
Extra: Verify by size first, then by label.

---

Q: [Ch03 / Embedded Filesystems] Why do SquashFS and CramFS suit read-only root filesystems, causally?
A: Each block is compressed separately and never modified, which gives random access without any write machinery.
Extra: JFFS2 differs: it is a writable log of nodes on raw flash, not a compressed-in-place image.

---

Q: [Ch03 / Embedded Filesystems] Contrast: a SquashFS unpack fails at the superblock gate versus at the first data block. What does each failure point to?
A: Superblock-gate failure means the wrong magic or version. Failure at the first block means the wrong compression codec.
Extra: The superblock holds the magic, the version (offset 28) and the codec id (offset 20), so reading those fields separates the two cases.

---

Q: [Ch03 / Embedded Filesystems] Why is a 2-byte JFFS2 magic weak evidence by itself in a ~7.7 MB image?
A: About 7.7M / 65,536 ≈ 118 chance matches are expected, and 115 and 106 were observed in practice.
Extra: Treat such hits as candidates to check for structure (neighboring nodes, plausible sizes), not as proof of a filesystem.

---

Q: [Ch03 / Embedded Filesystems] A tool fails to unpack a region you believe is a filesystem. What should you conclude?
A: "Wrong variant" until the header proves otherwise, not "no filesystem".
Extra: Vendor-modified magics and codecs make failure the normal outcome for stock tools on custom images.

---

Q: [Ch03 / Embedded Filesystems] When should you stop trying more extraction tools and re-triage the image instead?
A: When entropy is flat near 8 bits per byte, or when two different tools fail at the same offset.
Extra: Near-8 entropy suggests encrypted or already-compressed data, so a different tool won't help.

---

Q: [Ch03 / Full Extraction Procedure] How do you distinguish "nonstandard" from "corrupted" when extraction fails?
A: A tool that can't find a known header at a believable offset points to nonstandard. A tool that finds a header-shaped region but chokes on the data stream after a confirmed-correct offset leans toward real corruption.
Extra: "Can't find a SQUASHFS superblock" alone is not evidence of damage.

---

Q: [Ch03 / Full Extraction Procedure] You see "non-standard signature" from binwalk and decide to re-acquire the dump. Why is that usually the wrong move?
A: The message describes the label, not the data, so the image is probably intact but renamed.
Extra: Check the hexdump and the label before assuming damage. A re-dump costs far more than a header check.

---

Q: [Ch03 / Full Extraction Procedure] Why can patching the magic bytes never fully fix an unrecognized SquashFS?
A: A patch fixes recognition only. It cannot change which compression algorithm produced the payload.
Extra: Header mismatch and compression mismatch are independent failures, so fixing one does not imply the other.

---

Q: [Ch03 / Full Extraction Procedure] After patching a magic, you get a different error than before. What does that tell you?
A: Recognition now passes, but it does not show that extraction works.
Extra: The new error may be a codec or data-stream failure, so diagnose it separately instead of declaring success.

---

Q: [Ch03 / Full Extraction Procedure] Order these extraction attempts cheapest-first: manual magic patch, plain `binwalk` scan, `binwalk -e` with sasquatch, vendor GPL source or custom decompressor.
A: Plain `binwalk` scan, then `binwalk -e` with sasquatch, then manual magic patch, then vendor GPL source or custom decompressor.
Extra: Each step costs more effort than the last. The GPL-source route is reserved for variant combinations sasquatch's table doesn't cover.

---

Q: [Ch03 / Full Extraction Procedure] Why is the manual magic-byte patch described as diagnostic rather than a guaranteed fix?
A: It confirms "renamed, not broken" but does nothing about a nonstandard codec in the payload.
Extra: Use it to decide whether further investment is justified, not as the endpoint.
