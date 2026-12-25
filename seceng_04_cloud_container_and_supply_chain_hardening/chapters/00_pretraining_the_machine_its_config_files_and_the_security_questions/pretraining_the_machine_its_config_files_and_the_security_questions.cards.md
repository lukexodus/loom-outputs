---
deck: Learning::seceng_04_cloud_container_and_supply_chain_hardening
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Processes] You end a process and its `/proc/PID` entry disappears. Why can you still start the same program again?
A: The process was only a running instance. The program file is still stored.
Extra: Ending an instance does not delete the instructions it was started from.

---

Q: [Ch00 / System Calls] Why must a process ask the kernel to access hardware instead of controlling it directly?
A: Processes run in a restricted mode, while the kernel controls the hardware.
Extra: This request boundary lets the kernel carry out or refuse the operation.

---

Q: [Ch00 / System Calls] A process connects part of a file to its memory and then reads it repeatedly. Has it bypassed the kernel because later reads need no fresh system call?
A: No. The kernel controlled the setup of that access.
Extra: Not every access requires its own system call.

---

Q: [Ch00 / Process Inspection] You saw PID 812 in `ps` earlier. Why should you re-check it before acting on that PID?
A: That process may have ended and the PID may now belong to another one.
Extra: `ps` is a snapshot, not a live or permanent identity.

---

Q: [Ch00 / Permission Checks] A non-root process owns a file. Owner bits are `---`, group bits are `rw-`, and the process is in the file's group. Can it read the file under the basic mode check?
A: No. Only the owner class applies.
Extra: The kernel does not add group or other permissions to the owner's permissions.

---

Q: [Ch00 / Permission Checks] Why is "other is always the least-privileged class" false?
A: Each class has its own bits, so other can be granted more than owner or group.
Extra: A non-owner outside the file's group gets exactly the other bits.

---

Q: [Ch00 / Permission Checks] A file should allow its owner to read and write, its group to read, and everyone else nothing. What numeric mode expresses this?
A: `640`
Extra: The digits are owner, group, then other, with read = 4 and write = 2.

---

Q: [Ch00 / Permission Checks] Root runs a root-owned script whose mode allows other users to write it. Why is root ownership no protection here?
A: Other users can change what root will later run.
Extra: Judge who can modify the file, not just whose name is on it.

---

Q: [Ch00 / Permission Checks] You remove a user's read permission after they have copied a secret from a file. What has `chmod` failed to undo?
A: Their possession of the copied secret.
Extra: Tightening a mode cannot retrieve information, so an exposed secret may need replacing.

---

Q: [Ch00 / Permission Testing] After tightening a file, the intended service can still read it. What second test is essential?
A: Confirm that an identity that should be denied actually fails.
Extra: A success test alone would also pass if everyone could read the file.

---

Q: [Ch00 / Mounts] Mounts exist at `/srv` and `/srv/reports`. Which one governs a lookup of `/srv/reports-old/a.txt`, assuming no other relevant mounts?
A: The `/srv` mount.
Extra: Mount points match whole path names, not string prefixes.

---

Q: [Ch00 / Mounts] `/data` is mounted `ro`, but another filesystem is mounted `rw` at `/data/cache`. Which mount option applies to a file under `/data/cache`?
A: `rw`, from the deeper visible mount.
Extra: Permission checks can still refuse the write.

---

Q: [Ch00 / Mounts] Files under a directory seem to vanish after another filesystem is mounted there. Why does this not prove they were deleted?
A: The later mount can hide what lies beneath its mount point.
Extra: Visibility through a path and existence of the underlying data are separate matters.

---

Q: [Ch00 / Mounts] The same data is reachable through an `ro` mount and an `rw` mount. Why is the data not protected from modification?
A: The read-only restriction covers only access through the `ro` mount.
Extra: A writer with sufficient permission can use the `rw` path.

---

Q: [Ch00 / Mounts] Why is "it is on a read-only mount, so writing to it cannot have an effect" unsafe for a device file?
A: Writing to a device file can still operate the device.
Extra: `ro` blocks filesystem changes, not necessarily I/O sent to a device.

---

Q: [Ch00 / YAML] What structure error does this block have if `readOnly` was meant to configure the container?

```yaml
container:
  name: web
readOnly: true
```

A: `readOnly` is a sibling of `container`, not a child of it.
Extra: Indentation determines the parent, even when the YAML loads successfully.

---

Q: [Ch00 / YAML] Why can `- name:web` load successfully yet fail to create a `name` field?
A: Without a space after the colon, the item is read as the string `name:web`.
Extra: Valid syntax does not guarantee the intended structure.

---

Q: [Ch00 / JSON and YAML] A correctly spelled setting with a valid value has no effect. What should you check before changing the value?
A: Its full key path.
Extra: A program may ignore a field placed under the wrong parent without rejecting it.

---

Q: [Ch00 / Addresses and Ports] In connecting to a service, what does the port identify that the IP address does not?
A: Which listener at that address should receive the connection.
Extra: The IP address says where on the network, while the port selects among listeners.

---

Q: [Ch00 / Listen Addresses] A server listens only on `127.0.0.1`. Can another machine connect to it directly over the network?
A: No. It accepts connections addressed to the local loopback address.
Extra: This limits direct access but does not rule out relaying through a local process.

---

Q: [Ch00 / Request Relaying] A public web service fetches any URL a visitor supplies. Why might a loopback-only admin service on the same network host still be exposed?
A: The web service can send the visitor's chosen request to it from inside.
Extra: The admin service receives a local connection even though an outsider chose the destination.

---

Q: [Ch00 / API Requests] A user cannot read a file directly, but a server running under another UID can. Why might an API request still reveal the file?
A: The server's process reads it using the server's permissions, then returns it.
Extra: The server needs its own authorization check on what the requester may obtain.

---

Q: [Ch00 / Identity] A request presents a valid credential for Alice. Why does this not by itself permit deleting a project?
A: Authentication identifies Alice, while authorization decides whether she may delete that project.
Extra: Permission depends on identity, action, and resource.

---

Q: [Ch00 / Credentials] A plain bearer token is copied from one program into an attacker's script. Why can the script still use it?
A: The server accepts the token from whoever holds it.
Extra: Possession is enough while the token remains valid and the server is reachable.

---

Q: [Ch00 / Credentials] How do narrower permissions and earlier expiry limit different aspects of token theft?
A: Narrower permissions limit what a copy can do. Earlier expiry limits how long it works.
Extra: Neither prevents copying.

---

Q: [Ch00 / Attack Paths] An attacker can edit a script that a privileged scheduled job runs. Why is that edit permission effectively powerful?
A: The attacker can choose code that runs with the job's privileges.
Extra: Control over what a privileged actor runs can confer its power.

---

Q: [Ch00 / Attack Paths] You remove one precondition from an attack path. Why can you not yet claim the target is safe?
A: Another path may reach the same harm without that precondition.
Extra: A mitigation may cut one route while leaving others intact.

---

Q: [Ch00 / Attack Paths] Why can reviewing permissions one at a time miss a serious escalation?
A: Several narrow permissions can combine into broad effective power.
Extra: Trace what one permission's result enables next.

---

Q: [Ch00 / Verification] A configuration file says access is denied. Why is this weaker evidence than a relevant probe of the running system?
A: The configuration shows intent, while the probe observes effect.
Extra: The probe speaks only for the identity, target, method, and moment tested.

---

Q: [Ch00 / Verification] A probe shows that identity A cannot write a file through one path. What may you conclude about every route to that data?
A: Nothing beyond the tested route.
Extra: Another identity, mount, or relay could still permit modification.

---

Q: [Ch00 / Remediation] You revoke an attacker's ability to modify a startup script. Why must you still inspect the script?
A: Blocking future edits does not undo changes already made.
Extra: Containment and restoration are separate tasks.

---

Q: [Ch00 / Invariants] Why is "the app is isolated" a weak security invariant?
A: It does not say who cannot do what to which object.
Extra: Make it testable by naming an observation that could prove the claim false.
