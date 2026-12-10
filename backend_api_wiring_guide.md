# Aether Command Center — Backend & API Wiring Guide

Use this checklist after exporting the project (**Export → ZIP**) to connect the simulated front-end handlers to your live Desktop services, APIs, and hardware.

---

## 1. Aether AI Autopilot & LAN Mesh Gateway
- **Desktop Local Model (Ollama):**
  - Start Ollama with LAN binding so your Mobile and PC dashboards can reach it:
    `OLLAMA_HOST=0.0.0.0:11434 ollama serve`
  - **Chat / Inference Endpoint:** `POST http://<DESKTOP_LAN_IP>:11434/api/chat`
  - **OpenAI-Compatible Endpoint:** `POST http://<DESKTOP_LAN_IP>:11434/v1/chat/completions`
  - **CORS:** Set `OLLAMA_ORIGINS=*` when serving the dashboard from GitHub Pages or localhost.
- **Cloud Fallback (Gemini API):**
  - `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=<API_KEY>`

---

## 2. GitHub Repo Scanner, Actions & Pages Sync
- **List Repos & Deployment Status:**
  - `GET https://api.github.com/users/mzamo-za/repos?sort=updated`
- **Workflow Runs (Passed / Queued / Failed):**
  - `GET https://api.github.com/repos/mzamo-za/<repo>/actions/runs`
- **Trigger GitHub Pages Rebuild / Sync:**
  - `POST https://api.github.com/repos/mzamo-za/<repo>/pages/builds`
- **Auth Header:** `Authorization: Bearer <GITHUB_PAT>` (scoped to `repo` + `workflow`).

---

## 3. Galaxy Fit3 Health Data
- **Android / Mobile Bridge (Health Connect):**
  - Sync your Galaxy Fit3 to **Samsung Health** → enable **Health Connect** on Android.
  - Expose a lightweight local REST bridge (e.g., Termux / Node or Home Assistant Companion):
    - `GET http://<PHONE_OR_HUB_IP>:8123/api/states/sensor.galaxy_fit3_steps`
    - `GET http://<PHONE_OR_HUB_IP>:8123/api/states/sensor.galaxy_fit3_sleep`
    - `GET http://<PHONE_OR_HUB_IP>:8123/api/states/sensor.galaxy_fit3_spo2`
- **Fields Mapped on Dashboard:** `steps`, `sleep_start`, `sleep_end`, `sleep_duration`, `spo2`, `blood_glucose`, `hydration_ml`.

---

## 4. Desktop Local Music & Movie Streaming
- **In-Browser Local Picker (Already Live):**
  - The **Load File** button uses `URL.createObjectURL(file)` to play local audio/video directly from your Desktop disk with zero server required.
- **LAN Media Server (For Mobile & Smart TV Streaming):**
  - Run a lightweight static media server on your Desktop `~/Music` and `~/Movies` folders (or Plex / Jellyfin):
    - **Jellyfin API:** `GET http://<DESKTOP_LAN_IP>:8096/Items?IncludeItemTypes=Audio,Movie`
    - **Direct Stream URL:** `http://<DESKTOP_LAN_IP>:8096/Videos/<ITEM_ID>/stream?static=true`

---

## 5. AI Mail Triage & Tagging
- **Gmail API / IMAP Bridge:**
  - `GET https://gmail.googleapis.com/gmail/v1/users/me/messages?maxResults=20`
  - Pass subject + snippet to your local Ollama endpoint (`#1`) with a classification prompt returning one tag: `Jobs`, `Orders`, `Spam`, or `Dev`.

---

## 6. Live Currency Fluctuations (ZAR Base)
- **Free Live FX Endpoint (No Key Required / Low Latency):**
  - `GET https://open.er-api.com/v6/latest/ZAR`
  - Invert rates (`1 / data.rates.USD`, `1 / data.rates.EUR`, `1 / data.rates.GBP`, `1 / data.rates.CNY`) to display `USD/ZAR`, `EUR/ZAR`, `GBP/ZAR`, and `CNY/ZAR`.

---

## 7. Calendar `.ics` Persistence
- **In-Browser `.ics` Parser (Already Live):**
  - Parses `BEGIN:VEVENT` (`DTSTART`, `SUMMARY`) directly in the browser.
- **Persist Across Devices:**
  - Save `calEvents` to `localStorage` or sync a JSON object via a tiny GitHub Gist / Supabase table so events imported on Desktop appear on Mobile automatically.

---

## 8. YouTube Channel Studio & Comment Replies
- **Channel Stats (Subscribers, Views, Video Likes):**
  - `GET https://www.googleapis.com/youtube/v3/channels?part=statistics&mine=true`
  - Returns `subscriberCount`, `viewCount`, and `videoCount`.
- **Fetch Recent Comments:**
  - `GET https://www.googleapis.com/youtube/v3/commentThreads?part=snippet&allThreadsRelatedToChannelId=<CHANNEL_ID>&maxResults=10`
- **Reply to Comments Anywhere:**
  - `POST https://www.googleapis.com/youtube/v3/comments?part=snippet` with `{ "snippet": { "parentId": "<COMMENT_ID>", "textOriginal": "..." } }` using an OAuth 2.0 token scoped to `youtube.force-ssl`.

