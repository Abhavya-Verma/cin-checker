# CIN & LLPIN Checker — FileSure Take-Home Project

A lightweight, single-page web tool to validate Indian Corporate Identity Numbers (CIN) and LLP Identification Numbers (LLPIN) in bulk. Built with plain HTML, CSS, and JavaScript (no heavy frameworks).

## Features
- **Bulk Validation:** Paste one or hundreds of CINs/LLPINs at once (handles blank lines, extra spaces, and lowercase input).
- **Field-Level Diagnostics:** Checks length, listing status (`L`/`U`), NIC industry code, Indian state/UT codes (including legacy `UR`, `CG`, `DD`, and `LA`), incorporation year range (`1850–2026`), company type code, and registration number.
- **LLPIN Support:** Validates `AAA-1234` format and catches common mistakes like missing hyphens (`AAA1234`).
- **Duplicate Flagging:** Automatically detects repeated normalized entries and tags them (`Dup of #X`).
- **Performance & Export:** Uses `DocumentFragment` for fast batch rendering on large lists and exports results to CSV with a UTF-8 BOM for clean Excel opening.
- **Mobile Responsive:** Clean layout with thumb-friendly buttons and a horizontal swipe hint for narrow screens.

> **Disclaimer:** Validates format only—does not check live active/struck-off status on the MCA portal.

## Files
- `index.html` — Complete single-file web app.
- `ai-chats/review-chat.md` — Unedited AI code review and testing conversation.
