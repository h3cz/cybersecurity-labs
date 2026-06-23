# Rooting & Flashing a Custom ROM on My Old HTC

> Where the curiosity started. This is a reflection on tinkering with a phone I owned,
> reframed through what I now understand about mobile security.

## Summary

Years before I called any of this "security," I was unlocking the bootloader, rooting,
and flashing custom ROMs on my own HTC. At the time it was about control — making the
phone do what *I* wanted. Looking back, it was my first hands-on lesson in the boot chain,
privilege boundaries, and trust on a device.

## Environment

- Platform: personal HTC Android phone (a device I owned)
- Target type: my own hardware, offline tinkering
- Tools used: `fastboot`, `adb`, a custom recovery (TWRP), a community ROM
- Permission model: my device, my data — no third-party systems involved

## Concepts Practiced (named with hindsight)

- **Bootloader unlocking** — deliberately removing a vendor lock so unsigned images can boot.
- **Custom recovery** — replacing the stock recovery to flash images outside the OS.
- **Rooting** — gaining persistent superuser (`su`) on the device.
- **Verified boot / chain of trust** — what unlocking actually weakens.
- **Backup & restore (Nandroid)** — image the whole thing before you break it.

## What Actually Happened

The loop, roughly:

1. Unlock the bootloader (`fastboot oem unlock`) — which **wipes the device**, by design.
2. Flash a custom recovery so I could install images the stock OS wouldn't accept.
3. Take a full backup *before* touching anything else.
4. Flash a community ROM + the superuser package.
5. Brick it. Restore from backup. Try again. Learn why it broke.

The "brick it and recover" cycle taught me more than any guide did.

## Defensive Takeaways

This is the part I didn't appreciate as a kid:

- **Unlocking the bootloader breaks the chain of trust.** Verified boot exists so the
  device only runs signed, untampered images. Unlocking trades that guarantee for freedom —
  a real, conscious security trade-off, not a free win.
- **Root is the whole security boundary.** Once any app can get `su`, the per-app sandbox
  that protects your data is gone. Convenience and exposure are the same coin.
- **The mandatory wipe on unlock is a control, not an annoyance.** It stops someone from
  silently unlocking a *found* phone to read its data.
- **Backups are a security control too.** Being able to restore a known-good image is
  exactly recovery/resilience thinking, just at phone scale.

## What I Learned

I learned how a device boots, where privilege lives, and that "more access" almost always
means "less protected." The same instinct — *what's happening underneath the interface?* —
is what pulls me toward security now. The difference is that today I also ask *what does
this cost in trust, and who is it protecting against?*

## Follow-Up

- [ ] Read the AOSP Verified Boot docs end to end.
- [ ] Write a short note on Android's app sandbox + permission model.
- [ ] Compare mobile root vs. a Linux box's root — same idea, different blast radius.

---

*Authorized, educational, defensive use only. This describes tinkering with a device I
personally owned. Do not modify or access devices you do not own or have permission to test.*
