
# HVAC Field App — MVP Proposal & Plan (Client Copy)

Prepared for: <Client Name>
Prepared by: <Your Company / Your Name>
Date: <Today>

---

## 1) Goal (in plain English)
Make it easy for on‑site engineers to follow a step‑by‑step checklist on their phone, take photos for proof, and type short notes. Managers can create projects, assign workers, watch progress, and download a final report.

## 2) What the first version (MVP) includes
- **Projects & Members**: Manager creates a project and adds workers.
- **Checklists**: Each project can start a “Run” (a site visit) with a checklist.
- **Steps**: For each step, the worker can mark **Done**, add a **Photo**, and add a **Comment**.
- **Auto‑tracking**: The app stores **who** did it and **when**.
- **Statuses**: Project status can be **Active**, **Done**, or **Maintenance**.
- **Report**: At the end, a **PDF report** shows project info, each step, photos, comments, names, and timestamps.

> We will use simple words in the app so every worker can understand the steps.

## 3) What the first version does **not** include (yet)
- No offline‑first mode (requires internet). (We can add later.)
- No custom analytics dashboards. (Can add later.)
- No multi‑language UI. (Can add later.)
- No purchase/materials module. (Planned for later.)

This keeps the first release small, fast, and low‑risk.

## 4) Users and roles
- **Manager**: Creates projects, invites workers, makes runs, changes status, downloads reports.
- **Worker**: Sees assigned runs, completes steps with photos and comments.

## 5) How it will work (simple flow)
1. Manager adds a **Project** and invites workers.
2. Manager starts a **Run** (uses a checklist template).
3. Worker opens the run on the app.
4. Worker completes steps → marks **Done**, adds **Photo** and **Comment**.
5. When finished, the run is **Completed**.
6. Manager downloads the **Final Report (PDF)**.

## 6) Screens (sketch in words)
- **Login** → email & password.
- **Project List** → tap a project.
- **Runs** → list of current and past runs for that project.
- **Checklist** → categories (e.g., Drainage, Electrical). Inside each, steps with:
  - Title (simple English)
  - Done checkbox
  - Comment box (short note)
  - Add Photo button (camera or gallery)
- **Report** → button to generate and share the final PDF.

## 7) Data we store (high level)
- **Projects**: name, status, location, members
- **Runs**: which checklist template, who it’s assigned to, start/end time
- **Steps**: status, comment, photo, who did it, timestamp
- **Photos**: stored safely in cloud storage, linked to the step

## 8) Privacy & Security (plain English)
- Only people added to a project can see that project.
- Each action is linked to a user (who/when).
- Photos are stored securely and only visible to project members.

## 9) Report sample (what it looks like)
- **Cover**: Project name, location, date range, status
- **Summary**: Number of steps, who worked, final status
- **Details**: For each step → title, comment, photo thumbnail, who/when
- **Sign‑off**: Manager name, date, signature line (optional)

## 10) Timeline (MVP)
- **Week 1**: Set up app shell, login, and projects list.
- **Week 2**: Runs + checklist UI (steps, photos, comments).
- **Week 3**: Reporting (PDF) + basic polishing.
- **Week 4**: Pilot test and fixes.

*(Timelines can change if scope changes.)*

## 11) Success criteria (how we know it’s done)
- A manager can create a project and invite a worker.
- A worker can complete all steps in a run with photos/comments.
- A manager can download a PDF report with all step details.
- All data shows correct user names and times.

## 12) Next steps
- You (Client) share your current checklist (Excel).
- We rewrite steps in **basic English** and set which steps require **photos** and/or **comments**.
- We build the MVP and run a short pilot.

---

### Questions for you (Client)
1) Are these features enough for the first version?
2) Any steps in your checklist that require extra instructions or safety notes?
3) Do you need the report to include your logo and custom fields?

Thank you!
