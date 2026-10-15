# SecurePad

**by Dataxone Consulting Pvt. Ltd. — https://dataxone.com**

A small, fast, multi-tab notepad for Windows that can **password-protect notes with AES-256-GCM**.
Protected notes are saved as `.spd` files that only SecurePad can open â€” and only with the correct password.

Ships as a single standalone `SecurePad.exe` (no installer, no .NET runtime required).

## Features

**Everything Notepad does**
- Multiple tabs (Ctrl+N, Ctrl+W, Ctrl+Tab, middle-click or Ã— to close, double-click the tab strip for a new tab)
- Open / Save / Save As / Save All, drag-and-drop files onto the window
- Undo / Redo, Cut / Copy / Paste (always plain text), Find / Find Next / Find Previous / Replace, Go To line, Select All, Time/Date (F5)
- Word wrap, font chooser, zoom (Ctrl+Plus / Ctrl+Minus / Ctrl+0 / Ctrl+mouse-wheel), status bar (line, column, length, zoom, line ending, encoding)
- Page Setup and Print with headers and page numbers
- Encoding detection on open (UTF-8, UTF-8 BOM, UTF-16 LE/BE) and preservation on save
- Remembers font, zoom, word wrap and window placement

**Security**
- **Protect with Password** (Ctrl+Shift+P) or simply *Save As* with the `.spd` extension. Password length: 4â€“16 characters.
- Each note can have its own password; any number of notes can be protected with the same or different passwords.
- **Change Password** and **Remove Protection** (both require the current password).
- **Lock Protected Notes** (Ctrl+L): the key is wiped from memory and the content is kept only as ciphertext until the password is re-entered.
- **Auto-lock** after a configurable idle period (default 5 minutes), when Windows is locked, and optionally when the window is minimised.
- `.spd` files are associated with SecurePad (per-user, no admin needed) with their own document icon. Double-clicking a `.spd` opens it in the running SecurePad window.
- Writes are atomic (temp file + rename) so a crash mid-save can never leave a half-written or partially plaintext file.
- Plain text is never written to a `.spd` path; the app refuses rather than risk a confusing unencrypted file.
- Nothing is ever sent over the network. There is no telemetry and no password recovery.

**Feedback**
Please feel free to share your feedback at tools@dataxone.com 

**Submit Bugs**
Please report bugs under Github issues we will fix them as early as possible.
