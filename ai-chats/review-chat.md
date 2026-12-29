Hi!

Hi there! How can I help you today?

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8" />

<meta name="viewport" content="width=device-width, initial-scale=1.0" />

<title>CIN &amp; LLPIN Checker | FileSure</title>

<style>

:root {

--bg: #f8fafc;

--card: #ffffff;

--text: #0f172a;

--muted: #64748b;

--border: #e2e8f0;

--primary: #1d4ed8;

--primary-hover: #1e40af;

--valid-bg: #ecfdf5;

--valid-text: #065f46;

--valid-border: #a7f3d0;

--llp-bg: #eff6ff;

--llp-text: #1e40af;

--llp-border: #bfdbfe;

--invalid-bg: #fef2f2;

--invalid-text: #991b1b;

--invalid-border: #fecaca;

--warn-bg: #fffbeb;

--warn-text: #92400e;

--warn-border: #fde68a;

}



{ box-sizing: border-box; font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, sans-serif; }
body {

margin: 0;

background: var(--bg);

color: var(--text);

padding: 24px 16px 48px;

line-height: 1.5;

}



.container { max-width: 1080px; margin: 0 auto; }



header {

display: flex;

justify-content: space-between;

align-items: flex-end;

flex-wrap: wrap;

gap: 12px;

margin-bottom: 20px;

}

.brand { font-size: 13px; font-weight: 700; color: var(--primary); letter-spacing: 0.6px; text-transform: uppercase; }

h1 { margin: 2px 0 4px; font-size: 26px; letter-spacing: -0.3px; }

.subtitle { margin: 0; color: var(--muted); font-size: 14px; }



.card {

background: var(--card);

border: 1px solid var(--border);

border-radius: 14px;

padding: 20px;

box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);

margin-bottom: 20px;

}



label.input-label { display: block; font-size: 14px; font-weight: 600; margin-bottom: 8px; }

textarea {

width: 100%;

min-height: 140px;

padding: 12px 14px;

border: 1.5px solid #cbd5e1;

border-radius: 10px;

font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;

font-size: 14px;

resize: vertical;

color: var(--text);

}

textarea:focus { outline: none; border-color: var(--primary); box-shadow: 0 0 0 3px rgba(29, 78, 216, 0.12); }



.actions {

display: flex;

flex-wrap: wrap;

gap: 10px;

align-items: center;

margin-top: 12px;

}

button {

padding: 10px 18px;

border-radius: 8px;

font-size: 14px;

font-weight: 600;

cursor: pointer;

border: 1px solid transparent;

transition: background 0.15s ease;

}

.btn-primary { background: var(--primary); color: #fff; }

.btn-primary:hover { background: var(--primary-hover); }

.btn-secondary { background: #ffffff; color: var(--text); border-color: var(--border); }

.btn-secondary:hover { background: #f1f5f9; }

.btn-ghost { background: transparent; color: var(--muted); }

.btn-ghost:hover { color: var(--text); }



.hint { margin-left: auto; font-size: 12px; color: var(--muted); }



.notice {

padding: 12px 16px;

border-radius: 10px;

font-size: 14px;

margin-bottom: 16px;

display: none;

}

.notice.warn { background: var(--warn-bg); color: var(--warn-text); border: 1px solid var(--warn-border); }



.stats {

display: grid;

grid-template-columns: repeat(4, 1fr);

gap: 12px;

margin-bottom: 16px;

}

.stat-box {

background: var(--card);

border: 1px solid var(--border);

border-radius: 12px;

padding: 14px 16px;

}

.stat-box small { display: block; font-size: 12px; color: var(--muted); margin-bottom: 2px; }

.stat-box strong { font-size: 22px; }

.stat-box.ok strong { color: var(--valid-text); }

.stat-box.llp strong { color: var(--llp-text); }

.stat-box.err strong { color: var(--invalid-text); }



.table-wrap { overflow-x: auto; }

table { width: 100%; border-collapse: collapse; font-size: 13.5px; text-align: left; }

th {

background: #f8fafc;

color: var(--muted);

font-weight: 600;

padding: 11px 12px;

border-bottom: 1px solid var(--border);

white-space: nowrap;

}

td { padding: 12px; border-bottom: 1px solid var(--border); vertical-align: top; }

tr:last-child td { border-bottom: none; }

.mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-weight: 600; white-space: nowrap; }



.badge {

display: inline-block;

padding: 3px 8px;

border-radius: 999px;

font-size: 12px;

font-weight: 600;

white-space: nowrap;

}

.badge.valid { background: var(--valid-bg); color: var(--valid-text); border: 1px solid var(--valid-border); }

.badge.llp { background: var(--llp-bg); color: var(--llp-text); border: 1px solid var(--llp-border); }

.badge.invalid { background: var(--invalid-bg); color: var(--invalid-text); border: 1px solid var(--invalid-border); }

.error-detail { color: var(--invalid-text); font-size: 13px; }

.muted-cell { color: var(--muted); }



footer { text-align: center; font-size: 12px; color: var(--muted); margin-top: 24px; }



@media (max-width: 700px) {

.stats { grid-template-columns: repeat(2, 1fr); }

.hint { margin-left: 0; width: 100%; }

header { flex-direction: column; align-items: flex-start; }

}

</style>

</head>

<body>

<div class="container">

<header>

<div>

<div class="brand">FileSure • Identifier Decoder</div>

<h1>CIN &amp; LLPIN Checker</h1>

<p class="subtitle">Paste one or more Indian Corporate Identity Numbers (CIN) or LLP Identification Numbers (LLPIN), one per line.</p>

</div>

</header>



<div class="card">

<label class="input-label" for="bulkInput">Paste CINs / LLPINs (one per line)</label>

<textarea id="bulkInput" placeholder="L17110MH1973PLC019786&#10;AAA-1234&#10;U72900KA2020PTC134567"></textarea>

<div class="actions">

<button class="btn-primary" onclick="processList()">Check List</button>

<button class="btn-secondary" onclick="loadSamples()">Load Sample Mix</button>

<button class="btn-secondary" id="exportBtn" onclick="downloadCSV()" style="display:none;">Download CSV</button>

<button class="btn-ghost" onclick="clearAll()">Clear</button>

<span class="hint">Handles spaces, lowercase &amp; blank lines automatically.</span>

</div>

</div>



<div id="noticeBox" class="notice warn"></div>



<div id="resultsSection" style="display:none;">

<div class="stats">

<div class="stat-box"><small>Total Lines</small><strong id="statTotal">0</strong></div>

<div class="stat-box ok"><small>Valid Companies (CIN)</small><strong id="statCin">0</strong></div>

<div class="stat-box llp"><small>Valid LLPs (LLPIN)</small><strong id="statLlp">0</strong></div>

<div class="stat-box err"><small>Invalid Entries</small><strong id="statInvalid">0</strong></div>

</div>



<div class="card" style="padding:0; overflow:hidden;">

<div class="table-wrap">

<table>

<thead>

<tr>

<th>#</th>

<th>Input</th>

<th>Status</th>

<th>Entity Type</th>

<th>Listed?</th>

<th>State</th>

<th>Year</th>

<th>Company Type / Notes</th>

</tr>

</thead>

<tbody id="resultsBody"></tbody>

</table>

</div>

</div>

</div>



<footer>

Format-level validation based on MCA CIN (21-character) and LLPIN (AAA-1234) structures.

</footer>

</div>



<script>

const STATE_CODES = {

AN: "Andaman & Nicobar", AP: "Andhra Pradesh", AR: "Arunachal Pradesh", AS: "Assam",

BR: "Bihar", CH: "Chandigarh", CT: "Chhattisgarh", DL: "Delhi", DN: "Dadra & Nagar Haveli",

GA: "Goa", GJ: "Gujarat", HP: "Himachal Pradesh", HR: "Haryana", JH: "Jharkhand",

JK: "Jammu & Kashmir", KA: "Karnataka", KL: "Kerala", LD: "Lakshadweep",

MH: "Maharashtra", ML: "Meghalaya", MN: "Manipur", MP: "Madhya Pradesh",

MZ: "Mizoram", NL: "Nagaland", OR: "Odisha", PB: "Punjab", PY: "Puducherry",

RJ: "Rajasthan", SK: "Sikkim", TN: "Tamil Nadu", TR: "Tripura", TS: "Telangana",

UK: "Uttarakhand", UP: "Uttar Pradesh", WB: "West Bengal"

};



const COMPANY_TYPES = {

PTC: "Private Limited Company",

PLC: "Public Limited Company",

FTC: "Foreign Company",

GOI: "Government of India Company",

SGC: "State Government Company",

NPL: "Section 8 (Non-Profit)",

OPC: "One Person Company",

ULL: "Unlimited Liability Company"

};



let lastResults = [];



function validateIdentifier(raw) {

const cleaned = raw.trim().toUpperCase();

const currentYear = new Date().getFullYear();



// 1. Check LLPIN format (AAA-1234)

const llpinPattern = /^[A-Z]{3}-\d{4}$/;

if (llpinPattern.test(cleaned)) {

return {

input: cleaned,

status: "Valid",

entity: "LLP (LLPIN)",

listed: "N/A",

state: "Not encoded",

year: "Not encoded",

notes: "Limited Liability Partnership",

badgeClass: "llp",

isError: false

};

}



// 2. Check close-but-invalid LLPIN (e.g., AAA1234 missing hyphen)

if (/^[A-Z]{3}\d{4}$/.test(cleaned)) {

return makeError(cleaned, "LLPIN is missing the hyphen (expected format: AAA-1234).");

}

if (cleaned.includes("-") && cleaned.length <= 10) {

return makeError(cleaned, "Invalid LLPIN format. Expected 3 letters, a hyphen, and 4 digits (e.g. AAA-1234).");

}



// 3. Check CIN length

if (cleaned.length !== 21) {

return makeError(

cleaned,

`Expected 21 characters for a CIN (got ${cleaned.length}) or 8 characters for an LLPIN (AAA-1234).`

);

}



// 4. Detailed CIN diagnostics

const listing = cleaned[0];

const industry = cleaned.slice(1, 6);

const stateCode = cleaned.slice(6, 8);

const yearStr = cleaned.slice(8, 12);

const typeCode = cleaned.slice(12, 15);

const regNo = cleaned.slice(15, 21);



const issues = [];

if (listing !== "L" && listing !== "U") {

issues.push(`First letter must be 'L' (Listed) or 'U' (Unlisted), found '${listing}'.`);

}

if (!/^\d{5}$/.test(industry)) {

issues.push(`Characters 2–6 (NIC industry code) must be 5 digits, found '${industry}'.`);

}

if (!/^[A-Z]{2}$/.test(stateCode)) {

issues.push(`Characters 7–8 (State code) must be 2 letters, found '${stateCode}'.`);

} else if (!STATE_CODES[stateCode]) {

issues.push(`'${stateCode}' is not a recognised Indian state/UT code.`);

}

if (!/^\d{4}$/.test(yearStr)) {

issues.push(`Characters 9–12 (Year) must be 4 digits, found '${yearStr}'.`);

} else {

const yearNum = parseInt(yearStr, 10);

if (yearNum < 1850 || yearNum > currentYear) {

issues.push(`Incorporation year ${yearNum} is out of valid range (1850–${currentYear}).`);

}

}

if (!/^[A-Z]{3}$/.test(typeCode)) {

issues.push(`Characters 13–15 (Company type) must be 3 letters, found '${typeCode}'.`);

}

if (!/^\d{6}$/.test(regNo)) {

issues.push(`Last 6 characters (Registration number) must be digits, found '${regNo}'.`);

}



if (issues.length > 0) {

return makeError(cleaned, issues.join(" "));

}



const typeLabel = COMPANY_TYPES[typeCode] ? `${COMPANY_TYPES[typeCode]} (${typeCode})` : `Other (${typeCode})`;

return {

input: cleaned,

status: "Valid",

entity: "Company (CIN)",

listed: listing === "L" ? "Listed" : "Unlisted",

state: `${STATE_CODES[stateCode]} (${stateCode})`,

year: yearStr,

notes: `${typeLabel} • NIC ${industry} • Reg ${regNo}`,

badgeClass: "valid",

isError: false

};

}



function makeError(input, reason) {

return {

input,

status: "Invalid",

entity: "—",

listed: "—",

state: "—",

year: "—",

notes: reason,

badgeClass: "invalid",

isError: true

};

}



function processList() {

const rawText = document.getElementById("bulkInput").value;

const lines = rawText.split(/\r?\n/).map(l => l.trim()).filter(l => l.length > 0);

const noticeBox = document.getElementById("noticeBox");

const resultsSection = document.getElementById("resultsSection");

const exportBtn = document.getElementById("exportBtn");



if (lines.length === 0) {

noticeBox.style.display = "block";

noticeBox.textContent = "Please paste at least one CIN or LLPIN (one per line), or click 'Load Sample Mix' to try it out.";

resultsSection.style.display = "none";

exportBtn.style.display = "none";

return;

}



noticeBox.style.display = "none";

lastResults = lines.map(validateIdentifier);



let cinCount = 0, llpCount = 0, invalidCount = 0;

const tbody = document.getElementById("resultsBody");

tbody.innerHTML = "";



lastResults.forEach((row, idx) => {

if (row.badgeClass === "valid") cinCount++;

else if (row.badgeClass === "llp") llpCount++;

else invalidCount++;



const tr = document.createElement("tr");

tr.innerHTML = `

<td class="muted-cell">${idx + 1}</td>

<td class="mono">${escapeHtml(row.input)}</td>

<td><span class="badge ${row.badgeClass}">${row.status}</span></td>

<td>${row.entity}</td>

<td>${row.listed}</td>

<td>${row.state}</td>

<td>${row.year}</td>

<td class="${row.isError ? "error-detail" : ""}">${escapeHtml(row.notes)}</td>

`;

tbody.appendChild(tr);

});



document.getElementById("statTotal").textContent = lastResults.length;

document.getElementById("statCin").textContent = cinCount;

document.getElementById("statLlp").textContent = llpCount;

document.getElementById("statInvalid").textContent = invalidCount;



resultsSection.style.display = "block";

exportBtn.style.display = "inline-block";

}



function loadSamples() {

document.getElementById("bulkInput").value = [

"L17110MH1973PLC019786",

"U72900KA2020PTC134567",

"aaa-1234",

"AAA1234",

"X17110XX2099PLC019786",

"ABC123"

].join("\n");

processList();

}



function clearAll() {

document.getElementById("bulkInput").value = "";

document.getElementById("resultsSection").style.display = "none";

document.getElementById("noticeBox").style.display = "none";

document.getElementById("exportBtn").style.display = "none";

lastResults = [];

}



function downloadCSV() {

if (!lastResults.length) return;

const headers = ["Input", "Status", "Entity Type", "Listed", "State", "Year", "Company Type / Notes"];

const rows = lastResults.map(r => [r.input, r.status, r.entity, r.listed, r.state, r.year, r.notes]);

const csv = [headers, ...rows].map(r => r.map(v => `"${String(v).replace(/"/g, '""')}"`).join(",")).join("\n");

const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });

const url = URL.createObjectURL(blob);

const a = document.createElement("a");

a.href = url;

a.download = "cin-llpin-results.csv";

a.click();

URL.revokeObjectURL(url);

}



function escapeHtml(str) {

return String(str).replace(/[&<>"']/g, s => ({

"&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"

})[s]);

}

</script>

</body>

</html> I'm building a single-page CIN & LLPIN Checker for a FileSure take-home project using AI. Here is my current index.html draft. Please review it for edge cases (empty input, spaces, lowercase, very long lists, invalid state codes, future years), mobile responsiveness, and clarity for CAs/lawyers.

This is a clean, readable draft—the diagnostic breakdown for invalid CINs, the missing-hyphen catch for LLPINs, and the CSV export are strong touches.

Here is a targeted review of the bugs, edge cases, mobile polish, and CA/lawyer-specific details worth fixing before you submit.

1. Critical CSS Bug
On line 28, there is a typo in your universal selector:

CSS
- { box-sizing: border-box; ... }
Because it's a hyphen instead of an asterisk (*), the browser ignores the entire rule—meaning box-sizing: border-box and your font stack aren't actually being applied. Change - to *.

2. Edge Cases & Validation Logic
Empty input, spaces, and lowercase: Handled well. .trim().toUpperCase() and .filter(l => l.length > 0) cover blank lines, leading/trailing spaces, and mixed case.

Bonus improvement: People often paste Excel columns with internal spaces or commas (e.g., AAA - 1234 or L17110 MH 1973...). Stripping internal spaces/tabs (raw.replace(/\s+/g, "").toUpperCase()) or splitting on commas as well as newlines makes pasting from spreadsheets seamless.

Invalid state codes: STATE_CODES covers most states, but check these MCA-specific quirks:

Old/legacy codes: Older CINs use UR (Uttarakhand/Uttaranchal) or CG (sometimes seen instead of CT for Chhattisgarh).

Missing UTs: DD (Daman & Diu) is missing (even though it merged with DN, legacy CINs still carry DD). LA (Ladakh) is also missing.

Future years: Handled cleanly using new Date().getFullYear().

Company type codes: Currently, you only check /^[A-Z]{3}$/, so a fake code like XYZ passes as Other (XYZ). Consider flagging unrecognized 3-letter codes as a warning (or adding common MCA codes like GAP, NPL, FLC, ULT, OPC, SGC, GOI, FTC, PTC, PLC).

Very long lists (performance & UX):

Inside processList(), you call tbody.appendChild(tr) inside a loop, triggering a DOM reflow for every row. For 1,000+ rows, append to a DocumentFragment first and append the fragment once to tbody.

Consider adding a soft cap or a warning banner if someone pastes >5,000 lines, or a search/filter bar (All / Valid CIN / Valid LLPIN / Invalid) so a CA checking 200 clients can jump straight to the errors.

Duplicate entries: CAs frequently paste overlapping client lists. Tracking duplicates (e.g., flagging "Duplicate of row #2") is a small touch that prevents double-counting.

3. Mobile Responsiveness
Your @media (max-width: 700px) rules handle the stats grid and header nicely. Two small improvements:

Table scrolling cue: On a phone, .table-wrap { overflow-x: auto; } hides columns off-screen with no visual hint that the user can swipe right. Adding a subtle min-width: 680px on table (so columns don't squish) plus a tiny mobile-only caption like "← Swipe table to view all columns →" helps.

Touch targets & buttons: On narrow screens, making .actions button flex-grow (flex: 1 1 auto;) makes them easier to tap with a thumb.

4. Clarity for CAs & Lawyers
Disclaimer on "Format vs. Live MCA Status": Your footer says "Format-level validation", which is accurate, but for compliance professionals it's worth making slightly louder in the notice area or header subtitle—e.g., "Validates format only—does not verify active/struck-off status on the MCA portal." Otherwise, someone might assume "Valid" means "Active."

Exact MCA terminology: Change Listed? to Listing Status and Company Type / Notes to Classification / Diagnostics.

CSV export polish: Your CSV escaping handles quotes properly. Adding a UTF-8 BOM ("\uFEFF" + csv) ensures Excel on Windows opens symbols like • cleanly instead of garbled text. Also consider adding a Copy Invalid Rows button so a lawyer can quickly email back only the broken IDs to their client.

Quick Drop-In Fix for the Top Bugs
At minimum, update these three spots right away:

CSS
/* Fix the universal selector typo */
* { box-sizing: border-box; font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, sans-serif; }
JavaScript
// Add legacy/missing UT codes to STATE_CODES
DD: "Daman & Diu", LA: "Ladakh", UR: "Uttarakhand (Legacy)",
JavaScript
// Use DocumentFragment in processList() for large lists
const fragment = document.createDocumentFragment();
lastResults.forEach((row, idx) => {
  // ... build tr ...
  fragment.appendChild(tr);
});
tbody.appendChild(fragment);
JavaScript
// Add UTF-8 BOM for clean Excel CSV imports
const blob = new Blob(["\uFEFF" + csv], { type: "text/csv;charset=utf-8;" });
Want me to return the complete updated index.html with all these fixes?

Yes
Good points. Keep the single-file HTML/CSS/JS setup so it stays easy to host on GitHub Pages, and don't add heavy frameworks. Update the code with the CSS fix, missing/legacy state codes (DD, LA, UR), documentfragment for performance, duplicate flagging, and the UTF-8 BOM for CSV export.

Here is the updated, single-file index.html ready for GitHub Pages. It keeps zero external dependencies while adding the CSS fix, missing/legacy state codes (DD, LA, UR, CG), DocumentFragment batch rendering, duplicate flagging, and the UTF-8 BOM for clean Excel CSV exports.

HTML
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CIN &amp; LLPIN Checker | FileSure</title>
  <style>
    :root {
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --valid-bg: #ecfdf5;
      --valid-text: #065f46;
      --valid-border: #a7f3d0;
      --llp-bg: #eff6ff;
      --llp-text: #1e40af;
      --llp-border: #bfdbfe;
      --invalid-bg: #fef2f2;
      --invalid-text: #991b1b;
      --invalid-border: #fecaca;
      --warn-bg: #fffbeb;
      --warn-text: #92400e;
      --warn-border: #fde68a;
      --dup-bg: #f1f5f9;
      --dup-text: #475569;
      --dup-border: #cbd5e1;
    }

    * { box-sizing: border-box; font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, sans-serif; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      padding: 24px 16px 48px;
      line-height: 1.5;
    }

    .container { max-width: 1080px; margin: 0 auto; }

    header {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 20px;
    }
    .brand { font-size: 13px; font-weight: 700; color: var(--primary); letter-spacing: 0.6px; text-transform: uppercase; }
    h1 { margin: 2px 0 4px; font-size: 26px; letter-spacing: -0.3px; }
    .subtitle { margin: 0; color: var(--muted); font-size: 14px; }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      box-shadow: 0 4px 16px rgba(15, 23, 42, 0.04);
      margin-bottom: 20px;
    }

    label.input-label { display: block; font-size: 14px; font-weight: 600; margin-bottom: 8px; }
    textarea {
      width: 100%;
      min-height: 140px;
      padding: 12px 14px;
      border: 1.5px solid #cbd5e1;
      border-radius: 10px;
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 14px;
      resize: vertical;
      color: var(--text);
    }
    textarea:focus { outline: none; border-color: var(--primary); box-shadow: 0 0 0 3px rgba(29, 78, 216, 0.12); }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      margin-top: 12px;
    }
    button {
      padding: 10px 18px;
      border-radius: 8px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      border: 1px solid transparent;
      transition: background 0.15s ease;
    }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-hover); }
    .btn-secondary { background: #ffffff; color: var(--text); border-color: var(--border); }
    .btn-secondary:hover { background: #f1f5f9; }
    .btn-ghost { background: transparent; color: var(--muted); }
    .btn-ghost:hover { color: var(--text); }

    .hint { margin-left: auto; font-size: 12px; color: var(--muted); }

    .notice {
      padding: 12px 16px;
      border-radius: 10px;
      font-size: 14px;
      margin-bottom: 16px;
      display: none;
    }
    .notice.warn { background: var(--warn-bg); color: var(--warn-text); border: 1px solid var(--warn-border); }

    .stats {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      margin-bottom: 16px;
    }
    .stat-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 16px;
    }
    .stat-box small { display: block; font-size: 12px; color: var(--muted); margin-bottom: 2px; }
    .stat-box strong { font-size: 22px; }
    .stat-box.ok strong { color: var(--valid-text); }
    .stat-box.llp strong { color: var(--llp-text); }
    .stat-box.err strong { color: var(--invalid-text); }

    .swipe-hint {
      display: none;
      font-size: 12px;
      color: var(--muted);
      text-align: center;
      padding: 8px 12px;
      border-bottom: 1px solid var(--border);
      background: #f8fafc;
    }

    .table-wrap { overflow-x: auto; }
    table { width: 100%; min-width: 720px; border-collapse: collapse; font-size: 13.5px; text-align: left; }
    th {
      background: #f8fafc;
      color: var(--muted);
      font-weight: 600;
      padding: 11px 12px;
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }
    td { padding: 12px; border-bottom: 1px solid var(--border); vertical-align: top; }
    tr:last-child td { border-bottom: none; }
    .mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-weight: 600; white-space: nowrap; }

    .badge {
      display: inline-block;
      padding: 3px 8px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      white-space: nowrap;
    }
    .badge.valid { background: var(--valid-bg); color: var(--valid-text); border: 1px solid var(--valid-border); }
    .badge.llp { background: var(--llp-bg); color: var(--llp-text); border: 1px solid var(--llp-border); }
    .badge.invalid { background: var(--invalid-bg); color: var(--invalid-text); border: 1px solid var(--invalid-border); }
    .badge.dup { background: var(--dup-bg); color: var(--dup-text); border: 1px solid var(--dup-border); margin-left: 6px; font-size: 11px; }

    .error-detail { color: var(--invalid-text); font-size: 13px; }
    .muted-cell { color: var(--muted); }

    footer { text-align: center; font-size: 12px; color: var(--muted); margin-top: 24px; }

    @media (max-width: 700px) {
      .stats { grid-template-columns: repeat(2, 1fr); }
      .actions button { flex: 1 1 auto; }
      .hint { margin-left: 0; width: 100%; }
      .swipe-hint { display: block; }
      header { flex-direction: column; align-items: flex-start; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <div class="brand">FileSure • Identifier Decoder</div>
        <h1>CIN &amp; LLPIN Checker</h1>
        <p class="subtitle">Paste Indian Corporate Identity Numbers (CIN) or LLP Identification Numbers (LLPIN), one per line. Validates format only—does not check active/struck-off status on MCA.</p>
      </div>
    </header>

    <div class="card">
      <label class="input-label" for="bulkInput">Paste CINs / LLPINs (one per line)</label>
      <textarea id="bulkInput" placeholder="L17110MH1973PLC019786&#10;AAA-1234&#10;U72900KA2020PTC134567"></textarea>
      <div class="actions">
        <button class="btn-primary" onclick="processList()">Check List</button>
        <button class="btn-secondary" onclick="loadSamples()">Load Sample Mix</button>
        <button class="btn-secondary" id="exportBtn" onclick="downloadCSV()" style="display:none;">Download CSV</button>
        <button class="btn-ghost" onclick="clearAll()">Clear</button>
        <span class="hint">Handles spaces, lowercase, duplicates &amp; blank lines.</span>
      </div>
    </div>

    <div id="noticeBox" class="notice warn"></div>

    <div id="resultsSection" style="display:none;">
      <div class="stats">
        <div class="stat-box"><small>Total Lines</small><strong id="statTotal">0</strong></div>
        <div class="stat-box ok"><small>Valid Companies (CIN)</small><strong id="statCin">0</strong></div>
        <div class="stat-box llp"><small>Valid LLPs (LLPIN)</small><strong id="statLlp">0</strong></div>
        <div class="stat-box err"><small>Invalid Entries</small><strong id="statInvalid">0</strong></div>
      </div>

      <div class="card" style="padding:0; overflow:hidden;">
        <div class="swipe-hint">&larr; Swipe table to view all columns &rarr;</div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>#</th>
                <th>Input</th>
                <th>Status</th>
                <th>Entity Type</th>
                <th>Listing Status</th>
                <th>State</th>
                <th>Year</th>
                <th>Classification / Diagnostics</th>
              </tr>
            </thead>
            <tbody id="resultsBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <footer>
      Format-level validation based on MCA CIN (21-character) and LLPIN (AAA-1234) structures. Always verify live filing status on the MCA portal.
    </footer>
  </div>

  <script>
    const STATE_CODES = {
      AN: "Andaman & Nicobar", AP: "Andhra Pradesh", AR: "Arunachal Pradesh", AS: "Assam",
      BR: "Bihar", CG: "Chhattisgarh (Legacy)", CH: "Chandigarh", CT: "Chhattisgarh",
      DD: "Daman & Diu", DL: "Delhi", DN: "Dadra & Nagar Haveli", GA: "Goa",
      GJ: "Gujarat", HP: "Himachal Pradesh", HR: "Haryana", JH: "Jharkhand",
      JK: "Jammu & Kashmir", KA: "Karnataka", KL: "Kerala", LA: "Ladakh",
      LD: "Lakshadweep", MH: "Maharashtra", ML: "Meghalaya", MN: "Manipur",
      MP: "Madhya Pradesh", MZ: "Mizoram", NL: "Nagaland", OR: "Odisha",
      PB: "Punjab", PY: "Puducherry", RJ: "Rajasthan", SK: "Sikkim",
      TN: "Tamil Nadu", TR: "Tripura", TS: "Telangana", UK: "Uttarakhand",
      UP: "Uttar Pradesh", UR: "Uttarakhand (Legacy)", WB: "West Bengal"
    };

    const COMPANY_TYPES = {
      PTC: "Private Limited Company",
      PLC: "Public Limited Company",
      FTC: "Foreign Company",
      GOI: "Government of India Company",
      SGC: "State Government Company",
      NPL: "Section 8 (Non-Profit)",
      OPC: "One Person Company",
      ULL: "Unlimited Liability Company"
    };

    let lastResults = [];

    function validateIdentifier(raw) {
      const cleaned = raw.replace(/\s+/g, "").toUpperCase();
      const currentYear = new Date().getFullYear();

      // 1. Check LLPIN format (AAA-1234)
      const llpinPattern = /^[A-Z]{3}-\d{4}$/;
      if (llpinPattern.test(cleaned)) {
        return {
          input: cleaned,
          status: "Valid",
          entity: "LLP (LLPIN)",
          listed: "N/A",
          state: "Not encoded",
          year: "Not encoded",
          notes: "Limited Liability Partnership",
          badgeClass: "llp",
          isError: false,
          duplicateOf: null
        };
      }

      // 2. Check close-but-invalid LLPIN (e.g., AAA1234 missing hyphen)
      if (/^[A-Z]{3}\d{4}$/.test(cleaned)) {
        return makeError(cleaned, "LLPIN is missing the hyphen (expected format: AAA-1234).");
      }
      if (cleaned.includes("-") && cleaned.length <= 10) {
        return makeError(cleaned, "Invalid LLPIN format. Expected 3 letters, a hyphen, and 4 digits (e.g. AAA-1234).");
      }

      // 3. Check CIN length
      if (cleaned.length !== 21) {
        return makeError(
          cleaned,
          `Expected 21 characters for a CIN (got ${cleaned.length}) or 8 characters for an LLPIN (AAA-1234).`
        );
      }

      // 4. Detailed CIN diagnostics
      const listing = cleaned[0];
      const industry = cleaned.slice(1, 6);
      const stateCode = cleaned.slice(6, 8);
      const yearStr = cleaned.slice(8, 12);
      const typeCode = cleaned.slice(12, 15);
      const regNo = cleaned.slice(15, 21);

      const issues = [];
      if (listing !== "L" && listing !== "U") {
        issues.push(`First letter must be 'L' (Listed) or 'U' (Unlisted), found '${listing}'.`);
      }
      if (!/^\d{5}$/.test(industry)) {
        issues.push(`Characters 2–6 (NIC industry code) must be 5 digits, found '${industry}'.`);
      }
      if (!/^[A-Z]{2}$/.test(stateCode)) {
        issues.push(`Characters 7–8 (State code) must be 2 letters, found '${stateCode}'.`);
      } else if (!STATE_CODES[stateCode]) {
        issues.push(`'${stateCode}' is not a recognised Indian state/UT code.`);
      }
      if (!/^\d{4}$/.test(yearStr)) {
        issues.push(`Characters 9–12 (Year) must be 4 digits, found '${yearStr}'.`);
      } else {
        const yearNum = parseInt(yearStr, 10);
        if (yearNum < 1850 || yearNum > currentYear) {
          issues.push(`Incorporation year ${yearNum} is out of valid range (1850–${currentYear}).`);
        }
      }
      if (!/^[A-Z]{3}$/.test(typeCode)) {
        issues.push(`Characters 13–15 (Company type) must be 3 letters, found '${typeCode}'.`);
      }
      if (!/^\d{6}$/.test(regNo)) {
        issues.push(`Last 6 characters (Registration number) must be digits, found '${regNo}'.`);
      }

      if (issues.length > 0) {
        return makeError(cleaned, issues.join(" "));
      }

      const typeLabel = COMPANY_TYPES[typeCode] ? `${COMPANY_TYPES[typeCode]} (${typeCode})` : `Other (${typeCode})`;
      return {
        input: cleaned,
        status: "Valid",
        entity: "Company (CIN)",
        listed: listing === "L" ? "Listed" : "Unlisted",
        state: `${STATE_CODES[stateCode]} (${stateCode})`,
        year: yearStr,
        notes: `${typeLabel} • NIC ${industry} • Reg ${regNo}`,
        badgeClass: "valid",
        isError: false,
        duplicateOf: null
      };
    }

    function makeError(input, reason) {
      return {
        input,
        status: "Invalid",
        entity: "—",
        listed: "—",
        state: "—",
        year: "—",
        notes: reason,
        badgeClass: "invalid",
        isError: true,
        duplicateOf: null
      };
    }

    function processList() {
      const rawText = document.getElementById("bulkInput").value;
      const lines = rawText.split(/\r?\n/).map(l => l.trim()).filter(l => l.length > 0);
      const noticeBox = document.getElementById("noticeBox");
      const resultsSection = document.getElementById("resultsSection");
      const exportBtn = document.getElementById("exportBtn");

      if (lines.length === 0) {
        noticeBox.style.display = "block";
        noticeBox.textContent = "Please paste at least one CIN or LLPIN (one per line), or click 'Load Sample Mix' to try it out.";
        resultsSection.style.display = "none";
        exportBtn.style.display = "none";
        return;
      }

      const seen = new Map();
      let dupCount = 0;
      lastResults = lines.map((line, idx) => {
        const result = validateIdentifier(line);
        if (seen.has(result.input)) {
          result.duplicateOf = seen.get(result.input);
          dupCount++;
        } else {
          seen.set(result.input, idx + 1);
        }
        return result;
      });

      if (dupCount > 0) {
        noticeBox.style.display = "block";
        noticeBox.textContent = `Heads up: Found ${dupCount} duplicate ${dupCount === 1 ? "entry" : "entries"} in your list (tagged below).`;
      } else {
        noticeBox.style.display = "none";
      }

      let cinCount = 0, llpCount = 0, invalidCount = 0;
      const tbody = document.getElementById("resultsBody");
      tbody.innerHTML = "";
      const fragment = document.createDocumentFragment();

      lastResults.forEach((row, idx) => {
        if (row.badgeClass === "valid") cinCount++;
        else if (row.badgeClass === "llp") llpCount++;
        else invalidCount++;

        const dupBadge = row.duplicateOf
          ? `<span class="badge dup" title="Matches row #${row.duplicateOf}">Dup of #${row.duplicateOf}</span>`
          : "";

        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td class="muted-cell">${idx + 1}</td>
          <td class="mono">${escapeHtml(row.input)}</td>
          <td><span class="badge ${row.badgeClass}">${row.status}</span>${dupBadge}</td>
          <td>${row.entity}</td>
          <td>${row.listed}</td>
          <td>${row.state}</td>
          <td>${row.year}</td>
          <td class="${row.isError ? "error-detail" : ""}">${escapeHtml(row.notes)}</td>
        `;
        fragment.appendChild(tr);
      });

      tbody.appendChild(fragment);

      document.getElementById("statTotal").textContent = lastResults.length;
      document.getElementById("statCin").textContent = cinCount;
      document.getElementById("statLlp").textContent = llpCount;
      document.getElementById("statInvalid").textContent = invalidCount;

      resultsSection.style.display = "block";
      exportBtn.style.display = "inline-block";
    }

    function loadSamples() {
      document.getElementById("bulkInput").value = [
        "L17110MH1973PLC019786",
        "U72900KA2020PTC134567",
        "U74999UR2012PTC000123",
        "aaa-1234",
        "AAA - 1234",
        "AAA1234",
        "X17110XX2099PLC019786",
        "ABC123"
      ].join("\n");
      processList();
    }

    function clearAll() {
      document.getElementById("bulkInput").value = "";
      document.getElementById("resultsSection").style.display = "none";
      document.getElementById("noticeBox").style.display = "none";
      document.getElementById("exportBtn").style.display = "none";
      lastResults = [];
    }

    function downloadCSV() {
      if (!lastResults.length) return;
      const headers = ["Row", "Input", "Status", "Duplicate Of", "Entity Type", "Listing Status", "State", "Year", "Classification / Diagnostics"];
      const rows = lastResults.map((r, i) => [
        i + 1,
        r.input,
        r.status,
        r.duplicateOf ? `Row #${r.duplicateOf}` : "",
        r.entity,
        r.listed,
        r.state,
        r.year,
        r.notes
      ]);
      const csv = [headers, ...rows].map(r => r.map(v => `"${String(v).replace(/"/g, '""')}"`).join(",")).join("\n");
      const blob = new Blob(["\uFEFF" + csv], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "cin-llpin-results.csv";
      a.click();
      URL.revokeObjectURL(url);
    }

    function escapeHtml(str) {
      return String(str).replace(/[&<>"']/g, s => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      })[s]);
    }
  </script>
</body>
</html>
Summary of Changes
CSS Fix: Fixed the universal selector typo (- → *).

Missing & Legacy State Codes: Added DD (Daman & Diu), LA (Ladakh), UR (Uttarakhand Legacy), and CG (Chhattisgarh Legacy).

Performance: Switched table rendering inside processList() to a DocumentFragment so large lists append in a single DOM operation.

Duplicate Flagging: Added a Map to detect repeated normalized entries (including those that only differed by spaces/case), displays a count in the notice banner, tags them with a Dup of #X badge, and includes a Duplicate Of column in the CSV.

CSV Export: Added the \uFEFF UTF-8 BOM prefix so Excel on Windows renders • and other characters cleanly.

Mobile & Clarity Polish: Added min-width: 720px with a mobile-only swipe hint, thumb-friendly full-width action buttons on narrow screens, and clearer CA/lawyer wording (Listing Status, Classification / Diagnostics, and an explicit MCA portal disclaimer).

Give me 8 tricky test cases (mixing valid/invalid CINs, valid/invalid LLPINs, extra spaces, duplicates, and edge-case years) that I can paste into my bulk textarea to verify everything works.

Paste this block directly into your textarea to test all the validation rules, legacy codes, duplicate detection, and edge cases at once:

Plaintext
L17110MH1973PLC019786
  u74999ur2012ptc000123  
U72900DD2026PTC134567
l17110 mh 1973 plc 019786
AAA - 1234
AAA1234
U72900KA2027PTC134567
U72900XX1849PTC134567
What each line tests
#	Test Case	Expected Result	What It Verifies
1	L17110MH1973PLC019786	Valid (Company / CIN)	Standard listed company (L), Maharashtra (MH), PLC.
2	 u74999ur2012ptc000123 	Valid (Company / CIN)	Trims leading/trailing spaces, uppercases, and recognizes legacy Uttarakhand code (UR).
3	U72900DD2026PTC134567	Valid (Company / CIN)	Recognizes UT code DD (Daman & Diu) and accepts the current year (2026) as the upper boundary.
4	l17110 mh 1973 plc 019786	Valid + Dup of #1	Strips internal spaces, uppercases, and catches the duplicate against Row #1.
5	AAA - 1234	Valid (LLP / LLPIN)	Strips spaces around the hyphen to match AAA-1234.
6	AAA1234	Invalid	Triggers the specific missing-hyphen LLPIN diagnostic.
7	U72900KA2027PTC134567	Invalid	Flags future incorporation year (2027 > 2026).
8	U72900XX1849PTC134567	Invalid	Multi-error diagnostic: catches both invalid state code (XX) and year below 1850 (1849).
Expected Summary Stats: Total Lines: 8 | Valid Companies (CIN): 4 | Valid LLPs (LLPIN): 1 | Invalid Entries: 3 | Notice banner: 1 duplicate entry tagged on Row #4.
