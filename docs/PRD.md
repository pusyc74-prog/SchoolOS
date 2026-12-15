# SchoolOS — Product Requirements and Handoff

**Owner:** Denis, Alacrity Solutions (India, IST)
**Status:** v0.6. Feature-complete for a first school. Every test passes on a real Frappe v16 stack in CI. Not yet installed on a live school server.
**Code:** https://github.com/pusyc74-prog/SchoolOS (branch `main`, last commit `8ae7e10` at the time of this handoff)

> **For the next Claude:** read this whole document before changing anything. Section 2 lists
> the owner's preferences: they are firm and have been repeated, so don't re-propose things they
> rejected. Section 13 has the state of play, and section 14 has the next steps. The README,
> `docs/GO_LIVE.md` and `docs/UAT.md` complement this file.

---

## 1. What we are building and why

A white-label school management app sold to Indian schools (starting in Maharashtra). Each school
gets **its own branded app**: their name, logo and colour, which the school can show off to
parents. The business earns a **monthly maintenance fee** per school.

Rather than writing an ERP from scratch, SchoolOS is an **add-on app on Frappe Framework v16 +
ERPNext v16 + Frappe HR v16 + Frappe Education v16** (all GPL-3.0, open source). Frappe gives us
students, guardians, attendance, timetable, assessments, fees (Sales Invoices), payments,
accounting, HR, permissions and a back-office "Desk" for free. SchoolOS adds:

- the parts schools actually feel: dashboards per role, parent alerts, homework, learning progress,
  leave, calendar/gallery, fee reminders, board-format report cards, an installable mobile app
- Indian specifics: CBSE and Maharashtra report cards, a Marathi UI, Tally export, ₹ formatting
  in lakh/crore, WhatsApp

**Rule: never modify Frappe/ERPNext/HR/Education core code.** Everything lives in this app (hooks,
custom fields, own doctypes, whitelisted APIs), so upstream upgrades stay safe.

**First prospect:** *Infant Jesus School*. A branded demo has been built and is on Netlify (section 11).

## 2. Owner preferences and constraints (firm)

1. **Lowest possible cost.** Avoid paid services where a free or direct option exists:
   - WhatsApp goes straight through Meta's Cloud API, not resellers.
   - SMS/DLT is not used.
   - Hosting is a cheap VPS or Oracle Cloud's free tier.
   - The demo is a static site on Netlify (free).
2. **The school pays for its own server**, in its own name (about ₹600–2,100/month VPS). App
   store listings, when they happen, are made from the school's own developer accounts.
3. **No hardware business.** No biometric devices, GPS trackers or RFID. Don't propose them.
4. **No pricing tiers** (Basic/Pro/Premium were rejected). Instead: **module switches**. Everything is
   on by default, and the school admin turns off what it doesn't need (SchoolOS Settings → Modules).
5. **AI/LLM features are parked.** (A "Colibri" local-LLM idea was discussed and parked.) Don't add
   AI unless asked.
6. **Claude acts as the developer.** Denis is not a programmer: explain in plain words, show
   visuals and screenshots, and test before claiming anything works.
7. **UI direction** (from Denis's feedback, in order):
   - Early: "dashboards should look out of the world".
   - Then: "too cluttered, categorise with more tabs, less info per screen, should not look too AI".
     This removed hero gradients, decorative lines and gauges, and introduced one topic per section.
   - Then (with screenshots of another college's app as reference): "make it a bit more modern".
     This brought in a native-app feel: a slide-in menu with icons, a white app bar with a bell,
     a phone bottom bar, rings for percentages, coloured subject cards, timetable cards with breaks.
   - **Current state = that last version.** Keep it clean and modern, not decorative.
8. Marathi wording was machine-written and **should be checked by a native speaker** before a real
   school uses it.
9. He works on a Mac (Docker setup exists). He has also had only a Windows laptop at times.

## 3. Users and what each one gets

| Role | How identified | Main screens |
|---|---|---|
| **Parent** | Guardian linked to user (or same email) | Per child: Today, Homework, Attendance, Fees (pay online), Progress, Leave, Notices, Timeline; School calendar |
| **Student** | Student linked to user | Same as one child, without fees actions |
| **Teacher** | User → Employee → Instructor | Today (to-do + timetable), Attendance, Homework, Lessons (syllabus log + notes), Leave approvals, Marks |
| **Principal** | Role *School Principal* / Education Manager / System Manager | Overview (needs-attention list), Attendance, Academics, Staff, Notices; Fees; Accounts; Calendar |
| **Office / accounts** | Accounts User/Manager (+ Academics User) | Fees (overview, students with dues, classes, payments, reminders), Accounts (approvals, bills, cash & bank) or Tally export |
| **School admin** | System Manager | Frappe Desk: settings, modules, imports, report card templates |

**Access rules (tested):**
- Parents see only their own children.
- Teachers may post homework, notes and lessons only for sections they teach.
- "Academics User" alone does **not** make someone a section admin, because Education teachers need
  that role just to mark attendance. Principals and office staff with no Instructor link are admins.
- Teachers can *view* any student. This is a deliberate choice, common in schools, and can be
  tightened if Denis asks.
- Fees and Accounts are blocked for teachers and parents.

## 4. Architecture

```
Browser / installed PWA  ──►  /school  (one page, vanilla JS: schoolos/public/js/school.js)
                                   │  calls only  schoolos.api.*  (JSON, whitelisted)
                                   ▼
             Frappe v16 site:  schoolos app  +  Education + HR + ERPNext + Frappe
                                   │
                    MariaDB 11.x · Redis · background workers · scheduler
```

- **API-first.** The page only talks to `schoolos.api.*`, so a future Flutter app can reuse the
  same endpoints.
- **Pure logic is separated from Frappe** (`api/compute*.py`, `report_card/builder.py`,
  `importer/parse.py`, `utils/`) and unit-tested without a database.
- **PWA:** the manifest and service worker are served by `api/pwa.py`, branded per school. It shows
  the last data when offline.
- **PDFs** (report cards, fee receipts) use wkhtmltopdf with Jinja templates. *Not* Chrome:
  Frappe's Chrome-based builder PDFs time out under load (found in CI), which is why the fee
  receipt has its own template.
- **CSRF:** `/school` creates the session's CSRF token. Without it, Frappe skips the CSRF check for
  website users. This was found by the smoke test.

### Repository map

```
schoolos/
  hooks.py              app hooks: install/migrate, doc events, scheduler (hourly retry, daily fee reminders + demo refresh)
  install.py            roles, custom fields, grading scales, settings defaults
  modules.py            module switches: enabled(key), require(key)
  setup_site.py         headless setup wizard (complete / complete_from_env) + go-live health check (check)
  demo.py               demo school (30 students...), make_demo(strict), daily refresh() on demo sites only
  api/
    common.py           roles, access checks (can_view_student, require_teaches_group, is_section_admin)
    dashboard.py        get_context, principal, teacher, parent, student
    fees.py             summary, remind, scheduled reminders, for_student, receipt (own template)
    accounts.py         summary (GL), approvals decide (posts with system rights + audit comment), Tally preview/export
    learning.py         syllabus coverage, lessons, notes, activity timeline
    leave.py            apply / withdraw / pending / decide
    homework.py, school_calendar.py, report_card.py, pwa.py
    compute.py, compute_fees.py, compute_accounts.py   pure logic (tested)
  alerts/               messages (EN/MR templates), engine (queue, dedup, WhatsApp/email, retry), events (absence)
  report_card/          builder.py (pure maths) + data.py
  importer/             Excel template, row checks, import job
  schoolos/doctype/     own doctypes (section 5)
  schoolos/print_format/schoolos_report_card   CBSE / Maharashtra PDF layout
  templates/includes/fee_receipt.html          A5 fee receipt
  www/school.html + .py the app page (shell markup lives here)
  public/js/school.js   the whole front end (~110 KB, vanilla JS, includes Marathi dictionary)
  public/css/school.css design system
  tests/test_integration.py, tests/test_logic.py   Frappe tests (66)
tests/                  pure-Python unit tests (51)
ci/                     full_stack.sh (CI install + tests), smoke.py (HTTP per role), ui_harness.js (renders every screen in Node)
deploy/                 provision.sh (one-command server install), backup.sh, update.sh
demo/                   static demo builder for Netlify (section 11)
docker/                 Mac/Docker dev setup
docs/                   SETUP_MAC, GO_LIVE, UAT, IMPORT, WHATSAPP, ACCOUNTS, this PRD
.github/workflows/ci.yml
```

## 5. Data model

**Own doctypes:**
- **SchoolOS Settings** (single): branding, module switches, alerts, WhatsApp, accounts mode / Tally ledgers, thresholds
- **SchoolOS Alert Log**
- **SchoolOS Circular**
- **SchoolOS Homework**
- **SchoolOS Lesson Log**
- **SchoolOS Event**
- **SchoolOS Album** (+ Album Photo)
- **SchoolOS Student Import**
- **Report Card Template** (+ Exam, Co-Scholastic Area)
- **Student Report Card** (+ Subject, Mark, Co-Scholastic)

**Custom fields on standard doctypes:**

| Doctype | Fields |
|---|---|
| Student | `schoolos_admission_no` |
| Guardian | `schoolos_alerts_opt_in` (default 1), `schoolos_consent_date` |
| Student Log | `schoolos_share_with_parent` |
| Student Leave Application | `schoolos_status` (Pending/Approved/Rejected), `schoolos_decision_note`, `schoolos_applied_by`, `schoolos_decided_by` |
| Purchase Invoice | `schoolos_rejected`, `schoolos_rejection_note` |

**Reused from Frappe/Education/ERPNext:**
- Student, Guardian, Program (class), Course (subject) + Course Topic (chapters)
- Student Group (section), Course Schedule (timetable), Student Attendance
- Assessment Plan / Result, Grading Scale, Student Leave Application
- Fee Schedule → Sales Invoice (with a `student` field), Payment Entry, GL Entry
- Purchase Invoice, Expense Claim, Holiday List, Employee / Employee Checkin

## 6. Functional requirements and business rules

### 6.1 Module switches
- Modules: `fees, accounts, homework, learning, report_cards, circulars, leave, calendar, staff`.
- All default **on**.
- When a module is off, its screens are hidden, its endpoints raise "X is turned off for this
  school", and its alerts and scheduled jobs stop. Data is kept.
- Every endpoint is guarded by `require(module)`. A test checks each switch.

### 6.2 Attendance and absence alerts
- Uses Education's Student Attendance.
- **One absence alert per child per day** (deduplicated), and by default only for today's date.
- No alert if the absence is covered by an approved leave.
- Low-attendance threshold is **75%** over a **30-day** window (both configurable).
- "Count leave as present" setting.

### 6.3 Alerts engine
- Every message is a SchoolOS Alert Log row per channel (WhatsApp / Email), deduplicated, and
  retried hourly.
- **Test Mode (`dry_run`, default ON)** logs "Dry Run" and sends nothing. It is turned off only on
  go-live day.
- WhatsApp uses Meta Cloud API template messages (templates in `docs/WHATSAPP.md`: absence, circular,
  report card, homework, fee reminder).
- Email templates exist in English and Marathi.
- Guardian opt-out is respected.

### 6.4 Fees
- Fee bills are Education's Sales Invoices with `student`.
- **Principal / office view:**
  - billed, collected (billed − outstanding, cross-checked with payment allocations), outstanding,
    overdue
  - collection %, collected today
  - monthly collection
  - **ageing buckets 0–30 / 31–60 / 61–90 / 90+ days late**
  - pending by class, by fee head, payment modes
  - defaulters (biggest overdue first) with one-tap or bulk reminders
- **Reminders:** manual reminders are deduplicated per day. Automatic daily reminders go out
  **3 days before due, on the due day, then every 7 days while overdue** (configurable).
- **Parents:** dues per child, Pay (Education's Razorpay checkout), payment history, receipt PDF
  (own A5 template).

### 6.5 Accounts
- **Full mode:**
  - income vs expenses by month for the fiscal year (India: April–March)
  - surplus, cash & bank balances, payables (overdue / due this week)
  - where the money goes, salary share (salary accounts are found by name)
- **Approvals:**
  - Draft Purchase Invoices and Expense Claims, decided from the dashboard. Reject needs a note.
  - Posting runs with system rights *after* SchoolOS's own approver check (the principal has no
    ERPNext purchase roles), with an audit comment naming the approver.
- **Tally mode:**
  - Exports fee bills as Sales vouchers and payments as Receipt vouchers.
  - Masters (ledgers) and vouchers come as **separate XML files**, plus an Excel copy.
  - Every voucher must balance. Debit lines are ISDEEMEDPOSITIVE=Yes with a negative AMOUNT.
  - Last export date and range are stored. See `docs/ACCOUNTS.md`.
  - Always test the import on a **test company** in Tally first.

### 6.6 Learning progress
- Teachers log lessons against Course Topics (chapters), with class notes, and write notes about a
  student (optionally shared with the parent).
- **Coverage = chapters done / total. Expected = share of the academic year elapsed.**
  Status is "ahead" if ≥ expected+10 points, "behind" if < expected−10, otherwise "on track".
- Parents see it in plain words: "6 of 12 chapters", "On track" / "2 chapters behind", plus the
  latest grade.
- Principal sees a class × subject matrix.

### 6.7 Leave
- Parents apply. Rules:
  - start no more than **7 days in the past**
  - at most **30 days** long
  - reason required
  - **no overlap with an existing request**, inclusive. SchoolOS checks this itself, because
    Education's own check misses ranges ending on the same day.
- The class teacher approves (it submits, and Education marks Leave attendance) or rejects (a note
  is required).
- The parent is emailed either way. A pending request can be withdrawn.

### 6.8 Homework
- Posted per section, by a teacher of that section only (or an admin).
- Parents are emailed. WhatsApp is optional and off by default, to save cost.
- Students and parents see what's due, flagged overdue or due today.

### 6.9 Calendar and gallery
- The month view merges: SchoolOS Events (audience: everyone / class / section), Holiday List,
  exams, and, for parents, fee due dates.
- Only published events are shown, and parents see only their family's classes.
- Albums with a full-screen viewer.

### 6.10 Report cards
- A template per class and year: exams, weightage, mark breakdown, co-scholastic areas,
  attendance, remarks.
- Generated for a whole section from submitted Assessment Results.
- **Overall % = grand total for plain marks**, or the weighted average when weights are used.
- Grade comes from the grading scale (CBSE 8-point, Maharashtra 9-point presets). Pass/fail per
  subject from the template's pass %.
- PDF layouts for CBSE and Maharashtra, with Marathi labels.
- Missing marks show "–".

### 6.11 Excel import
- One row per student. The flow is template → validate → background import.
- Per-row savepoints, so one bad row doesn't stop the rest.
- Siblings share Guardian records (matched by normalized mobile, `91XXXXXXXXXX`).
- Re-uploading **updates** students rather than duplicating them. Missing classes are optionally
  created.

### 6.12 Languages
- EN / मराठी toggle. The Marathi dictionary is inside `school.js` (`MR`), plus
  `translations/mr.csv`.
- Marathi alert emails and report-card labels.

## 7. UI / UX specification (current)

**Visual style**
- One typeface, Noto Sans + Noto Sans Devanagari.
- Brand navy (school's colour, default `#1E3A78` for the demo), white surfaces, light grey page.
- Colour is used only for status: green fine, amber needs a look, red needs action.
- Line icons.
- Rounded cards (16px) with very light shadows.

**Shell (same everywhere)**
- **Phone:**
  - white **app bar**: menu button, page title, **bell** (notice count), मराठी button
  - **slide-in menu**: school banner with logo, profile (avatar, name, role), the view and its
    sections with icons, other views, office tools, Admin, Log out
  - **bottom bar** with the first 4 sections + "More"
- **Laptop:** the menu is a fixed left **sidebar**. No bottom bar.

**Sections per view**
- **Parent / student:** Today · Homework · Attendance · Fees · Progress · Leave · Notices · Timeline.
  A child switcher appears when there are 2+ children.
- **Teacher:** Today · Attendance · Homework · Lessons · Leave (count) · Marks.
- **Principal:** Overview · Attendance · Academics · Staff · Notices.
- **Fees:** Overview · Students with dues · Classes · Payments.
- **Accounts:** Overview · Approvals (count) · Bills to pay · Cash & bank.
- **Calendar:** Calendar · Photos.

**Key components**
- Attendance and fees cards: big numbers plus a ring.
- Number cards with an icon chip; tapping one opens its section.
- "Needs attention" / "To do" rows that open the right section.
- Subject tiles that scroll sideways (pastel per subject).
- Progress course cards with a ring and "Chapters covered 6/12".
- Timetable period cards with teacher and room icons and break labels ("Short break, 15 min",
  "Lunch break", "Free period" for teachers).

**Don't reintroduce:** gradient hero bands, ruled/margin lines, big gauges, donut charts, lots of
pills, the orange "expected" marker on progress bars (Denis found it confusing).

**Code conventions**
- JS uses tabs. Pure functions belong in `compute_*`.
- New UI strings need a Marathi entry in `MR`.
- Keep the `data-*` hooks used by tests and the demo:
  - `data-sv`, `data-nav-sv`, `data-view`, `data-student`, `data-leave-ok`, `data-pay`
  - `#leave-form`, `#hw-form`, `form.paybox`
  - `#tabs`, `#bottom-nav`, `#menu-btn`, `#app`

## 8. Quality: tests and CI

| Layer | What | Count |
|---|---|---|
| Pure unit tests (`tests/`) | fees, ageing, reminders, coverage, accounts, Tally XML, report-card maths, importer, calendar, leave rules | 51 |
| Integration (`schoolos/tests/test_integration.py`) | every endpoint per role, access walls, module switches, alerts, report card PDFs, approvals, Tally, import | 32 |
| Logic (`schoolos/tests/test_logic.py`) | **every dashboard number recomputed independently from the database**, plus edge cases (dedup, audiences, opt-out, WhatsApp payload/failure/retry, email, Test Mode, leave limits/overlap, receipts, demo refresh) | 34 |
| Screen harness (`ci/ui_harness.js`) | renders every screen in EN/MR, Tally mode, modules off (Node, fake DOM) | 6 runs |
| HTTP smoke (`ci/smoke.py`) | logs in as principal/teacher/parent on a running server, every page and PDF, real write flows with the CSRF token, access refusals | ~73 checks |
| Demo browser test (`demo/test_site.js`) | Playwright through every demo app, every menu section, cross-app flows, installability | ~120 checks |
| Backup drill | backup → restore on a fresh site → counts match | 1 |

**CI** (`.github/workflows/ci.yml`) runs on every push to `main`:
1. **Quick job:** unit tests + screen harness + demo build and browser test.
2. **Full-stack job:** real MariaDB, installs Frappe/ERPNext/HR/Education v16 + SchoolOS, headless
   setup wizard, demo school, migrates twice, integration + logic tests, HTTP smoke, backup/restore
   drill.

Full logs are pushed to the **`ci-results` branch** (`LATEST.md`, `runs/<sha>/`). That lets a
sandboxed assistant read CI results even when the GitHub Actions API is blocked.
**Last run: all green at `8ae7e10`.**

**Bugs the tests caught and fixed:**
- teachers could post to sections they don't teach
- principal couldn't approve bills
- duplicate leave on the same day
- blank leave date crashed
- homework still visible with its module off
- parents had no CSRF protection
- leave/pay forms couldn't submit
- "09:15:" time format
- invalid phone pattern in current Chrome
- Chrome-PDF receipt timeouts

## 9. Deployment and go-live

- **Server:** the school's own Ubuntu 24.04 VPS. 2 vCPU/4 GB for up to ~800 students; 2–4 vCPU/8 GB
  for 800–2,500 students (about ₹900–2,100/month). Or the Oracle Cloud free ARM tier (the script
  supports arm64).
- **`deploy/provision.sh`:** one command installs everything:
  - Python 3.14 via uv, Node 24, MariaDB, Redis, nginx, supervisor
  - wkhtmltopdf, Devanagari fonts
  - HTTPS (Let's Encrypt), firewall, swap
  - site + apps, headless setup (INR, Asia/Kolkata, April–March FY)
  - nightly backups, health check
  - Test Mode stays ON. `DEMO=1` loads the demo school (sales servers only).
- **`deploy/backup.sh`:** nightly, 14 days kept locally, optional rclone `offsite:` (the school's
  Google Drive).
- **`deploy/update.sh`:** backup → maintenance mode → pull → migrate → build → check, and prints the
  rollback commands on failure.
- **`schoolos.setup_site.check`:** go-live health check (FIX/OK/WARN lines).
- **`docs/GO_LIVE.md`:** the two-week runbook, from Day −14 to Day +14:
  - DNS, WhatsApp/Razorpay approvals, configuration, data import, UAT, training
  - cut-over checklist, restore drill, rollback, monthly maintenance
- **`docs/UAT.md`:** the school's sign-off checklist (about 45 checks per role). No go-live without
  the principal's signature.
- **Not yet done:** `provision.sh` and `update.sh` have never run on a real server. The first
  install should be supervised and fixed live.

## 10. Local development

- **Mac/Docker:** see `docs/SETUP_MAC.md` (`docker/compose.yml` + `docker/setup.sh`), then
  `bench --site school.localhost execute schoolos.demo.make_demo`.
- **Demo logins:** `principal@demo.school`, `teacher@demo.school`, `parent@demo.school`,
  password `Demo@12345`.
- **Quick checks without a database:**

  ```
  python3 -m pytest tests -q
  node ci/ui_harness.js en
  python3 demo/build.py
  ```

## 11. Sales demo

- **`demo/`** builds a **static site** (no server) from the real `school.js` with sample data,
  branded per school:

  ```
  SCHOOL="Name" COLOR="#hex" MONOGRAM="ABC" python3 demo/build.py
  ```

  The output is `demo/site/`.
- **Contents:**
  - a launcher page (apps, install help, a 5-minute demo story, reset)
  - **5 installable PWAs:** `/parents/`, `/teachers/`, `/students/` (phone) and `/principal/`,
    `/office/` (desktop; office tools in the menu)
  - `/tour/`, a guided wireframe of every screen, including mock Desk screens (attendance tool,
    marks entry, import, report cards, circular, alert log, modules, settings, WhatsApp/email
    previews)
- **State** is shared between the apps on the *same device* (localStorage) and resets daily or
  with "Reset demo data". It does not sync across devices; that needs a real server.
- **Hosted on Netlify** by drag-and-drop of `demo/site/`. To update an existing site, use Site →
  Deploys → drop the folder (not app.netlify.com/drop, which creates a new site).
- **A live demo server** is `provision.sh` with `DEMO=1`. `demo.refresh` runs daily so the demo
  always looks like today.

## 12. Planned / not built

- Store mobile app (Flutter) with push notifications, reusing `schoolos.api.*`.
- Transport, library.
- Phone-OTP login for parents without email (today the office sets passwords).
- Weekly timetable (Mon–Sat tabs). The API currently returns today's periods only.
- AI features: parked.

## 13. State of play and known caveats

- Code-complete v0.6 with CI green. Demo for Infant Jesus School is on Netlify. The wireframe is
  published as a Claude artifact (owner can share it).
- **Caveats:**
  - Never installed on a live school server yet.
  - Marathi wording needs a native speaker.
  - GST treatment of fees is for the school's CA.
  - Test the Tally import on a test company first.
  - Salary detection in accounts is by account name.
  - Teachers can view any student (by design).
  - The demo doesn't sync across devices.
  - The Infant Jesus demo uses a placeholder "IJS" crest. The real logo, colours and address are
    still needed.
- Housekeeping: an old `smoke-actions` branch exists on GitHub and can be deleted.

## 14. Suggested next steps

1. Get Infant Jesus School's real logo, colours and address. Rebuild the demo (`demo/build.py`) and
   redeploy to Netlify.
2. First real install on the school's server, following `docs/GO_LIVE.md`. Fix whatever the first
   `provision.sh` run reveals.
3. Native-speaker review of Marathi strings (`MR` in `school.js`, `translations/mr.csv`, alert
   templates).
4. Then the roadmap items in section 12, as Denis prioritises.

## 15. Working agreements with Denis

- Start each task by saying what you'll do, then do it. Ask only when a wrong guess is costly.
- Show screenshots of UI changes. He decides visually.
- Run the tests before saying something works. Push to `main` and let CI confirm. Read results from
  the `ci-results` branch.
- Plain language, no jargon. He cares about cost, speed to market and the client's impression.
