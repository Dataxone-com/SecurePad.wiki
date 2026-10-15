# SecurePad — A Simple, Free and Secure Password Protected Notepad for Windows

**SecurePad** is a small, fast, multi-tab notepad for Windows that can
**password protect your notes with AES-256-GCM encryption**. It is a
simple, free and secure tool: no account, no subscription, no telemetry,
and nothing is ever sent over the internet.

Protected notes are saved as `.spd` files that only SecurePad can open —
and only with the correct password.

> **Free · Offline · No telemetry · Windows 10 and 11**

---

## Why SecurePad?

Windows Notepad is simple and fast, but it cannot keep anything private.
Everything it saves is plain text that anyone with access to the file can
read. SecurePad keeps the simplicity and adds real encryption.

- **Simple** — if you can use Notepad, you can use SecurePad
- **Free** — freeware, no paid tier, no licence key, no ads
- **Secure** — AES-256-GCM authenticated encryption on every protected note
- **Private** — works fully offline, zero network calls, no analytics
- **Lightweight** — fast to launch, small install, no admin rights needed

---

## Features

### Everything Notepad does
- Multiple tabs — `Ctrl+N`, `Ctrl+W`, `Ctrl+Tab`, middle-click or × to close
- Open, Save, Save As, Save All, plus drag and drop files onto the window
- Undo/Redo, Cut/Copy/Paste as plain text
- Find, Find Next, Find Previous, Replace, Go To line, Select All
- Insert time and date with `F5`
- Word wrap, font chooser, zoom (`Ctrl +` / `Ctrl -` / `Ctrl 0` / `Ctrl`+wheel)
- Status bar: line, column, length, zoom, line ending, encoding
- Page Setup and Print with headers and page numbers
- Encoding detection on open (UTF-8, UTF-8 BOM, UTF-16 LE/BE), preserved on save
- Remembers font, zoom, word wrap and window position

### Security
- **Protect with Password** — `Ctrl+Shift+P`, or just *Save As* with a `.spd` extension
- Password length 4–16 characters (**longer is stronger — use 16 where it matters**)
- **Each note has its own password**; reuse one across notes or keep them separate
- **Change Password** and **Remove Protection**, both requiring the current password
- **Lock Protected Notes** — `Ctrl+L` wipes the key from memory, leaving only ciphertext
- **Auto-lock** after idle time (5 minutes by default), when Windows locks,
  and optionally when the window is minimised
- `.spd` files are associated per user with their own icon — no admin rights required
- **Atomic saves** — temp file then rename, so a crash can never leave a half-written file
- Plain text is **never** written to a `.spd` path; SecurePad refuses rather than risk it
- **No network access, no telemetry, no password recovery**

---

## Quick start

1. Download and run SecurePad.
2. Type your note.
3. Press `Ctrl+Shift+P` (or *Save As* with a `.spd` extension).
4. Choose a password and confirm it.
5. Press `Ctrl+L` to lock, or let auto-lock do it for you.

Reopening the file asks for the password before showing anything.

---

## ⚠️ There is no password recovery

The password is the **only** key and it is never stored — not in the file,
not on your machine, not anywhere else. If you forget it, the note cannot
be opened by anyone, including the author of this software.

**Keep passwords for important notes in a password manager.**

---

## System requirements

| | |
|---|---|
| Operating system | Windows 10 or Windows 11 (64-bit) |
| Administrator rights | Not required |
| Internet connection | Not required — works fully offline |
| Licence | Freeware |
| Encryption | AES-256-GCM |

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Shift+P` | Protect the current note with a password |
| `Ctrl+L` | Lock all protected notes |
| `Ctrl+N` / `Ctrl+W` | New tab / close tab |
| `Ctrl+Tab` | Switch tabs |
| `Ctrl+O` / `Ctrl+S` | Open / Save |
| `Ctrl+F` / `F3` / `Ctrl+H` | Find / Find Next / Replace |
| `Ctrl+G` | Go to line |
| `F5` | Insert time and date |
| `Ctrl +` / `Ctrl -` / `Ctrl 0` | Zoom in / out / reset |

---

## Frequently asked questions

**Is SecurePad really free?**
Yes. It is freeware — no paid tier, no account, no subscription, no ads.

**What encryption does it use?**
AES-256-GCM. GCM is *authenticated* encryption, so a `.spd` file that has
been modified or corrupted fails to open rather than returning wrong text.

**Can I recover a forgotten password?**
No. There is no recovery and no back door. See the warning above.

**Does it send anything over the internet?**
No. There are no network calls at all — no telemetry, no analytics, no
update checks, no cloud sync.

**What is a `.spd` file?**
A SecurePad protected note. It contains only ciphertext, so other editors
show unreadable data. Double-clicking one opens it in SecurePad.

**Can I use it as an ordinary notepad?**
Yes. Protection is optional and per note. Plain `.txt` files work exactly
as they do in Notepad.

**Is there a macOS, Linux or mobile version?**
Not at present. SecurePad is Windows only.

---

## Links

- [Download the latest release](https://github.com/Dataxone-com/SecurePad/releases)
- [Product page](https://dataxone.com/password-protected-notepad-for-windows.html)
- Published by [Dataxone Consulting](https://dataxone.com/)