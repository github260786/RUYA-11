# RUYA Plan

**Project:** RUYA Batch 1 · EPCIC11 / D7507 / Contract 4600001127  
**CTR:** McDermott (MMEI / QMW) · **Client:** NOC / CPY · **OEM:** SEMCO  
**Owner:** Vu Nguyen — Telecom Commissioning Lead  
**Plan date:** 7 Dec 2026 (Asia/Saigon)  
**Status baseline:** mid-Nov 2026 knowledge (needs rebaseline from latest ICAPS)

This plan consolidates work from prior Cursor agents (OMEGA machine + cloud runs) into one actionable roadmap for RUYA-11.

---

## 1. What RUYA-11 is

Telecom **pre-commissioning & commissioning** of five wellhead platforms:

| Campaign | Platforms | Phase |
|---|---|---|
| Campaign 1 (live) | LA, MA, PA, QA, RA | Yard (ONQC / QMW Qingdao) → offshore OFF1/OFF2 |
| Campaign 2 (planning) | TA, UA, WA, XA | Next |

**ICAPS telecom subsystems (LSPS 1401–1412 + 1491):**  
PAGA A/B, LAN/TEL, VHF & Crane, UHF, GMDSS/SART, FO/SCS, CCTV, Entertainment, AIS, Inmarsat, LTE + offshore telecom.

**Workflow:** Pre-com → FAT → Energization (LUN/RFCC) → FTS → SAT → RFC/MCC/AOC.  
Cat A punches block RFC / energization.

Sister projects RUYA 12 / RUYA 13 are out of scope (reference only).

---

## 2. Operating picture (last known)

Snapshot used previously (~15-Nov from 12-Nov ICAPS; Week 43 MoM 13-Nov). **Do not treat as live truth until refreshed.**

| Metric | Last known |
|---|---|
| Onshore CCK/STS/PRC | ≈ 100% |
| Telecom ONQC FTS | ≈ 89% by count / ~79% by MH (~90 open FTS + 5 PRSV) |
| Heaviest open FTS | 1404 VHF/Crane |
| Open punches 14xx | ≈ 102 (Cat A 0 / B 69 / C 33) |
| Platform COMM | ~87–91% |
| Platform SAT | ~54–63% |
| Prior targets | LA/MA stop ~30-Nov; PA/QA/RA ~15-Dec — **reconfirm** |

**Hot risks still open at last review**
- SEMCO FSR demob (~24-Oct); remob unconfirmed
- UHF VO 002 — FT largely pushed offshore
- Pending CPY rulings (VHF deviation, crane VSWR, GMDSS Rx)
- MA OTP CRS open comments (S/N 29, 34, 35, 63, 90)
- Fireman-radio accessories; Inmarsat coax VSWR history

**Truth order for status**
1. Latest ICAPS export (`TASKS` sheet)
2. Telecom Command Center / Firestore (only after ICAPS upload is current)
3. Dated notes under `CLAUDE OUTPUT`
4. Older knowledge / Jul tracker — **never** for live %

---

## 3. What already exists

### Knowledge (OMEGA / prior agent store — not yet in this GitHub repo)
- Project summary, folder walkthrough, email archive synthesis (~6.7k msgs)
- Deep project knowledge (timeline, punches, SEMCO/CPY patterns, energization/OTP)
- Telecom Command Center research note
- iDocs C1 download status / manifest scaffolding

### Field pack (done)
- Crane VSWR Field Test Procedure **Rev02** (JB-only, PTT ON → VSWR ≤1.5; PTT OFF → N/A) — md / docx / pdf

### Software live today
- **Telecom Command Center:** https://ruya11telecom.netlify.app/
- Local canonical build: `TELECOM COMMAND CENTER\_WEB_DEPLOY` · **v19 multifilter** (2026-11-11)
- Stack: Netlify static + Firebase Firestore/Storage (`telecom-command-center`)
- Tabs: Dashboard · Commissioning Tracker · SAT · FTS/OTS · Data Connection
- Auth: shared client-side password (no Firebase Auth on live)
- Known gap: embedded SEED ICAPS still dated **28-Aug** at last review

### Blocked / unfinished
- **RUY-9:** Campaign 1 iDocs download — **0 / 176** verified PDFs  
  Portal: `https://eu-idocsxd.mcdermott.com/idocs/1627/home` (D7507)  
  List: `CLAUDE OUTPUT\RUYA11_Telecom_iDocs_Download_C1_SAT_Commissioning_18-Nov-2026.xlsx`

### This GitHub repo
- Placeholder only (`README.md`). Real artifacts still live on OMEGA disk.

---

## 4. Priority roadmap

### P0 — Trust the numbers (this week)
1. Pull latest ICAPS Task + Punch exports onto OMEGA.
2. Upload into Telecom Command Center → confirm Data Connection timestamp banner.
3. Recalculate ONQC FTS open set: `ACTIVITY=FTS` · `LOCATION=ONQC` · `DISCIPLINE=TELECOM` · progress `<100`.
4. Reconfirm sail-away / stop dates with PMT (LA/MA/PA/QA/RA).

### P1 — Drawing pack for C1 SAT (blocked on SSO machine)
5. Finish RUY-9: download **176** Campaign 1 docs (latest suitable rev) by `iDocs Document #`.
6. Write download log → run organizer script → quarantine any HTML false-downloads.
7. Breakdown to expect: BLD 61 · TER 38 · GA 23 · IWD 19 · DS 12 · FDS 11 · SAT 6 · BOM 6.

### P2 — Harden Telecom Command Center (before new features)
8. Canonicalize source: edit/deploy **only** `_WEB_DEPLOY` v19; archive root v17 HTML.
9. Add real auth (Firebase Auth prototype existed as v18a) or tightly limit Unlock users; remove/disable dangerous `resetAll` for shared sessions.
10. Wire EmailJS for Change Requests **or** remove the email affordance.
11. Fix stale Netlify URL references in Master Knowledge; keep WorkHub / RUYA 13 out of this app.

### P3 — Version control & agent memory (migrate off disk-only)
12. Seed this repo with:
    - `docs/` knowledge snapshots (sanitized; no secrets/passwords)
    - TCC `_WEB_DEPLOY` source (or submodule / sync script)
    - Field procedures under `field-packs/`
    - `AGENTS.md` / project rules for future Cursor agents
13. Keep live ICAPS exports and punch data **off git** (gitignore + local/OMEGA only).

### P4 — After data is trustworthy
14. Extend TCC only for real management pain (e.g. Cat A watchlist, SEMCO FSR presence, OTP CRS tracker) — not new tabs for their own sake.
15. Campaign 2 planning pack (TA/UA/WA/XA) when C1 yard closeout is stable.
16. More short technician procedures in the VSWR Rev02 style (one job, printable).

---

## 5. Decision log (locked)

| Decision | Rule |
|---|---|
| Status truth | Latest ICAPS > TCC/Firestore > dated CLAUDE notes > old trackers |
| FTS onshore filter | ACTIVITY=FTS · LOCATION=ONQC · DISCIPLINE=TELECOM · progress&lt;100 |
| Crane VSWR method | JB reference only; VSWR valid only with PTT ON |
| TCC source of truth | `_WEB_DEPLOY` v19 multifilter |
| Scope of this app | RUYA 11 telecom only — not WorkHub / RUYA 13 |
| iDocs C1 ownership | Desktop/OMEGA Chrome session after McDermott SSO — not a headless cloud agent |

---

## 6. Suggested next message to the agent

Pick **one** track so work stays focused:

1. **Rebaseline status** — “Em lấy ICAPS mới nhất và báo cáo FTS/punch/SAT cho LA–RA.”
2. **Finish iDocs C1** — “Anh đã login iDocs trên OMEGA; em tiếp tục download 176 docs theo manifest.”
3. **TCC harden** — “Em đưa `_WEB_DEPLOY` v19 vào repo và làm auth + ICAPS refresh plan.”
4. **Repo seed** — “Em commit knowledge docs + field packs (đã sanitize) vào GitHub RUYA-11.”

---

## 7. Open questions for anh Vũ

- Which ICAPS export file is current as of Dec 2026?
- LA/MA/PA/QA/RA actual stop / sail-away dates after late-Nov plan?
- SEMCO FSR remob confirmed or still open?
- Priority between iDocs pack vs TCC auth vs repo migration?
- Any sensitive paths that must stay OMEGA-only (never GitHub)?
