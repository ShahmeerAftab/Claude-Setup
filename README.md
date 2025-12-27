# Claude Code Free Setup – Windows (Simple Guide)

A beginner‑friendly guide to run **Claude Code for free** on Windows using **Google Gemini API**.

> Claude Code is normally a **paid tool**. In this setup, we connect it with **Google Gemini** so you can use it without a Claude subscription.

---

## What You Need

* Windows PC
* Internet connection
* 10–15 minutes

---

## Step 0: Install Node.js (Skip if Already Installed)

### Check Node.js version

Open **PowerShell** and run:

```powershell
node --version
```

* ✅ If you see **v18.x.x or higher** → skip to Step 1
* ❌ If you see an error or version lower than v18 → install Node.js

### Install Node.js

1. Go to [https://nodejs.org](https://nodejs.org)
2. Click **Download Node.js (LTS)**
3. Run the installer (`.msi` file)
4. Click **Next → Next → Install**
5. Finish installation
6. **Close all PowerShell windows**
7. Open a new PowerShell
8. Run `node --version` again to confirm

---

## Step 1: Get Google API Key

1. Visit: [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Sign in with Google
3. Click **Create API Key**
4. Copy your key (starts with `AIzaSy...`)

---

## Step 2: Install Claude Code & Router

Open **PowerShell** and run:

```powershell
npm install -g @anthropic-ai/claude-code @musistudio/claude-code-router
```

Wait until installation finishes.

---

## Step 3: Create Required Folders

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude-code-router"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude"
```

---

## Step 4: Set Google API Key (Important)

### Run PowerShell as Administrator

1. Search **PowerShell** in Start Menu
2. Right‑click → **Run as administrator**
3. Run (replace with your key):

```powershell
[System.Environment]::SetEnvironmentVariable('GOOGLE_API_KEY', 'YOUR_KEY_HERE', 'User')
```

4. **Close PowerShell completely**
5. Open a **new normal PowerShell**
6. Verify:

```powershell
echo $env:GOOGLE_API_KEY
```

You should see your API key.

---

## Step 5: Create Config File

1. Open **Notepad**
2. Paste the following exactly:

```json
{
  "LOG": true,
  "LOG_LEVEL": "info",
  "HOST": "127.0.0.1",
  "PORT": 3456,
  "API_TIMEOUT_MS": 600000,
  "Providers": [
    {
      "name": "gemini",
      "api_base_url": "https://generativelanguage.googleapis.com/v1beta/models/",
      "api_key": "$GOOGLE_API_KEY",
      "models": [
        "gemini-2.5-flash-lite",
        "gemini-2.0-flash"
      ],
      "transformer": {
        "use": ["gemini"]
      }
    }
  ],
  "Router": {
    "default": "gemini,gemini-2.5-flash-lite",
    "background": "gemini,gemini-2.5-flash-lite",
    "think": "gemini,gemini-2.5-flash-lite",
    "longContext": "gemini,gemini-2.5-flash-lite",
    "longContextThreshold": 60000
  }
}
```

⚠️ **Do NOT replace `$GOOGLE_API_KEY`** — it automatically uses the environment variable.

### Save File

* File → Save As
* File name:

```
%USERPROFILE%\.claude-code-router\config.json
```

---

## Step 6: Start Using Claude Code

### Terminal 1 – Start Router

```powershell
ccr start
```

Leave this running.

---

### Terminal 2 – Use Claude Code

```powershell
cd C:\your\project\folder
ccr code
```

Wait 10–20 seconds, then type:

```
hi
```

If Claude replies → ✅ setup is working!

---

## Quick Test

Try asking:

```
Create a file hello.txt with text "It works!"
```

---

## Daily Workflow

1. Terminal 1 → `ccr start`
2. Terminal 2 → `ccr code`
3. Exit anytime with `Ctrl + C`

---

## Troubleshooting

### Command not found

* Restart PowerShell

### Service not running

* Make sure `ccr start` is running

### Stuck on first start

* Wait 20–30 seconds (normal)

---

## Done 🎉

You now have **Claude Code running for free using Google Gemini** on Windows.

If this helped you, consider ⭐ starring the repository.
