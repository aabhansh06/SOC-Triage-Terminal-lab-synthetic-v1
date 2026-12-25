# soc-triage-terminal

An interactive SOC L1 investigation workbench in one HTML file. Eight
realistic alerts start as **Unreviewed** — inspect them, enrich them, assign
a verdict, and export the incident report. Every disposition is your own;
nothing is pre-filled.

## Repository layout

    soc-triage-terminal/
    ├── soc_triage_terminal.html   # the entire tool (single file)
    └── README.md                  # this file

There are no other files. No build step, no dependencies, no server.

## Requirements

A modern browser. That is all. The file uses only inline CSS and vanilla
JavaScript and works offline.

## Setup

    git clone https://github.com/<your-username>/soc-triage-terminal.git
    cd soc-triage-terminal

Open `soc_triage_terminal.html` in a browser — double-click works, or use
`file://` in the address bar. There is no install step.

## Usage

The terminal is at the centre of the page. Commands are typed at the prompt
` soc@triage:~$ ` and each one produces real output computed from the
dataset.

### Commands

| Command | What it does |
|---|---|
| `alerts` | List all alerts in the queue. Optional filter: `unreviewed`, `reviewed`, `tp`, `fp`, `escalated`. |
| `inspect <id>` | Full alert detail: metadata, MITRE mapping, affected asset, raw evidence, related alerts, current verdict. |
| `whois <ip>` | IP enrichment from the lab lookup table. Shows which alerts reference the IP. |
| `headers <id>` | HTTP request and response headers for alerts that carry HTTP evidence, plus the observed indicators. |
| `verdict <id> tp\|fp\|escalate "<rationale>"` | Record a disposition. The rationale is required and is included in the report. |
| `note <id> <text>` | Add a free-text investigation note. Timestamped. |
| `status` | Show current triage counts. |
| `report` | Preview the Markdown incident report in the terminal. |
| `export [md\|json]` | Download the report. No argument downloads both files. |
| `reset` | Clear all verdicts and notes. Asks for confirmation. |
| `clear` | Clear the terminal output. State is preserved. |
| `help` | List commands. |

### Suggested workflow

1. `alerts` to see the queue.
2. `inspect ALT-2026-0412-001` to open the first alert.
3. `whois 203.0.113.45` to enrich the source IP.
4. `headers ALT-2026-0412-003` when an alert carries HTTP evidence.
5. `note ALT-2026-0412-001 "12 failures, all from same source."` to record a finding.
6. `verdict ALT-2026-0412-001 tp "External brute force, no successful auth."` to close the disposition.
7. `status` to see progress.
8. `report` to preview, then `export` to download the Markdown and JSON.
9. `reset` when you want to start over.

### Keyboard shortcuts

- `↑` / `↓` — command history
- `Tab` — complete a command name
- `Ctrl+L` — clear the terminal (like a shell)
- Clicking anywhere on the terminal focuses the input

## Export workflow

- **`export`** downloads `soc-triage-report-YYYY-MM-DD.md` and
  `soc-triage-report-YYYY-MM-DD.json` in one step.
- **`export md`** downloads only the Markdown.
- **`export json`** downloads only the JSON.
- The Markdown contains: summary counts, per-alert detail with verdict and
  notes, and recommendations that adapt to which alerts are TP / FP / Escalated.
- The JSON contains the same data in a machine-readable shape
  (`summary`, `alerts[]` with `verdict` and `notes` per alert, `generated_at`,
  dataset metadata).

If an alert has not been reviewed, the report says **Unreviewed**. The report
never invents a disposition.

## State persistence

Verdicts and investigation notes save to `localStorage` under
`soc-triage-state-v1`. Closing and reopening the file restores them.
`reset` clears both. `clear` only clears the terminal output.

## Dataset

The dataset is `lab-synthetic-v1`:

- Eight alerts forming a coherent story: brute force → credential stuffing →
  HTTP beacon → DNS tunnelling → SMB lateral movement → encoded PowerShell →
  data exfiltration, plus one benign after-hours admin sign-in.
- All IPs come from RFC 5737 documentation ranges (203.0.113.0/24,
  198.51.100.0/24) and RFC 1918 private space (10.20.0.0/16).
- Hosts, users, and change tickets are invented. No real client data is present.
- The dataset ID is printed at the top of the terminal and inside every
  exported report.

The dataset is used to demonstrate triage workflow. It is not a capture of a
real incident, and the "findings" are fictional by design.

## Scope

This tool teaches SOC L1 triage mechanics:

- Alert queue review and filtering
- Evidence inspection and IP enrichment
- Disposition recording with a mandatory rationale
- Report generation and export

It is not a SIEM, not a SOAR, not an EDR, and not a real alert feed. It does
not connect to any external service. It does not pretend to be a live
production system.

## Design decisions

- **Single file.** Everything lives in `soc_triage_terminal.html`. Reading the
  file end to end is enough to understand the entire tool.
- **Light editorial theme.** Palette: `#FEF5ED` background, `#D3E4CD` soft
  surface, `#ADC2A9` borders, `#99A799` muted text, `#3D90D7` accent.
- **No pre-filled verdicts.** Every alert starts as Unreviewed. The tool
  cannot manufacture a disposition — the analyst must inspect and decide.
- **Real MITRE mappings.** T1110.001, T1078, T1071.001, T1071.004, T1021.002,
  T1059.001, and T1041 are real technique IDs, mapped to the correct tactics.
- **Real log field names.** Windows security events (4624, 4625, 4688, 4697,
  1102), proxy fields (`dst`, `method`, `uri`, `bytes_out`), and DNS fields
  (`qname`, `qtype`) use the names those systems actually emit.
- **Standard library only.** No external fonts, scripts, or CSS. Works offline.

## License

Add a license of your choice at the root of the repo if you plan to publish
it. MIT is a reasonable default for a tool of this size.
