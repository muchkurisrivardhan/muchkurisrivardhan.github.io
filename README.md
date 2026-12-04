# muchkurisrivardhan.github.io

Live site: **https://srivardhanmuchkuri.cloud/**

Preview without the 3D background (faster on low-end devices): `?lite`. Previous design archived in `_archive/portfolio-20261204/`.

## How to update the site (takes 2 minutes, works from any device)

All the content that changes lives in **`content.json`**. You never need to touch the HTML.

1. Open [content.json](https://github.com/muchkurisrivardhan/muchkurisrivardhan.github.io/blob/main/content.json) on GitHub
2. Click the **pencil icon** (✏️ Edit this file)
3. Make your change (see recipes below)
4. Click **Commit changes** → **Commit directly to main**
5. Done — the site updates automatically in about 1 minute

### Recipe: add a new achievement (Recent Wins section)

Add a line at the TOP of the `"achievements"` list:

```json
{ "date": "2026-08", "text": "Passed CompTIA Security+ on first attempt." },
```

### Recipe: add a new project

Add a block at the TOP of the `"projects"` list:

```json
{
  "title": "PCAP-Triage — SOC Triage CLI",
  "date": "2026",
  "icon": "network",
  "category": "security",
  "featured": true,
  "description": "One or two sentences about what it does.",
  "tags": ["Python", "Scapy", "Detection"],
  "link": "https://github.com/muchkurisrivardhan/pcap-triage",
  "demo": "https://muchkurisrivardhan.github.io/pcap-triage/"
},
```

Icons available: `network`, `wifi`, `shield`, `code`, `trophy`, `cert`

`category` (one of `security`, `infra`, `ai`, `apps`) drives the filter buttons. Add `"featured": true` to show a project as a big numbered case file in **Selected work** (keep it to 3–5).

`link` (source button) and `demo` (live button) are optional; leave them out if there is none.

### Recipe: add a skill or certification

Add the item to the matching list under `"skills"` or `"certifications"`.

### Rules

- Keep the commas right — every item ends with a comma EXCEPT the last one in a list. If the site sections come up empty after an edit, a comma is wrong; GitHub's editor highlights JSON errors in red.
- Only claim things that are true and shipped.
