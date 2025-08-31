
# HVAC Field App (MVP)

This repository will host the Android app and client docs for the HVAC field checklist MVP.

## What’s here now
- `docs/Client_Proposal_HVAC_Field_App_MVP.md` — client-facing plan (plain English).
- `docs/Report_Template_HVAC_MVP.md` — sample final report structure.
- `checklists/checklist_simplification_template.csv` — worksheet to convert the client’s checklist into simple English.

> Code will be added in the next step when we set up Android Studio.

## How to push this repo to GitHub (macOS step-by-step)

### 0) Create a GitHub account
1. Go to https://github.com and **Sign up** (or **Sign in** if you already have one).  
2. Verify your email if prompted.

### 1) Install Git (one-time)
- On macOS, open **Terminal** and run:
  ```bash
  xcode-select --install
  ```
  Choose **Install** when asked. This gives you Git and basic build tools.
- Check Git works:
  ```bash
  git --version
  ```

### 2) Download these starter files
- If you got a ZIP from ChatGPT, unzip it somewhere easy, like **Documents**.

Assuming you unzipped to `~/Documents/hvac-field-app`:
```bash
cd ~/Documents/hvac-field-app
```

### 3) Initialize a local repo
```bash
git init
git add .
git commit -m "chore: bootstrap repo with MVP docs and templates"
```

### 4) Create a new empty repo on GitHub
1. Go to https://github.com
2. Click the **+** (top-right) → **New repository**
3. **Repository name**: `hvac-field-app`
4. **Visibility**: choose **Private** or **Public** (your choice)
5. **IMPORTANT**: *Do not* tick “Add a README”, “Add .gitignore”, or “Add a license” — we already have those.
6. Click **Create repository**.

### 5) Connect your local repo to GitHub
On the page you see after creating the repo, copy the **HTTPS** URL. It looks like:
```
https://github.com/<your-username>/hvac-field-app.git
```
Then in Terminal (still inside the project folder):
```bash
git branch -M main
git remote add origin https://github.com/<your-username>/hvac-field-app.git
git push -u origin main
```

### 6) Confirm it’s there
- Refresh your GitHub repo page — you should see `docs/`, `checklists/`, `README.md`, `.gitignore`, `LICENSE`.

### 7) Optional: add a collaborator (your client or teammate)
- In your GitHub repo, go to **Settings → Collaborators** → **Add people** → type their GitHub username → **Add**.

---

## Next step (coming up)
We’ll install Android Studio, connect the app to Firebase, and run a tiny “Hello” screen. I’ll give you exact clicks and copy/paste commands.
