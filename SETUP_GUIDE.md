# ESLA (Everyday Small Light Agent) — Phone-Only Build & Install Guide

You do **not** need a laptop or coding knowledge to turn this project into an installable `ESLA.apk` on your Android 17 phone.

## Step 1: Build `ESLA.apk` for Free Using GitHub (5 Minutes)
1. Unzip `ESLA-Android-Project.zip` on your phone (using your Files app).
2. Open Chrome on your phone, go to **github.com**, and sign in (or create a free account).
3. Tap **+** (top right) → **New repository** → name it `ESLA` → tap **Create repository**.
4. Tap **uploading an existing file**, upload the unzipped project files (making sure `.github/workflows/build-apk.yml` is included), and tap **Commit changes**.
   - *Tip*: If your phone's browser hides `.github` folders, tap **Add file → Create new file**, type `.github/workflows/build-apk.yml`, and paste the contents of that file directly.
5. Open the **Actions** tab at the top of your repository → tap **Build ESLA APK** → tap **Run workflow**.
6. Wait ~4–5 minutes until you see a green checkmark ✅.
7. Tap the finished build → scroll to **Artifacts** → tap **ESLA-APK** to download the zip containing `app-debug.apk`.

## Step 2: Install & Set Up ESLA on Your Phone
1. Unzip `ESLA-APK.zip` and tap `app-debug.apk` to install **ESLA** (allow "Install from unknown sources" if Android asks).
2. Open **ESLA** and tap:
   - **Grant Mic, Calendar & Notification Access**
   - **Allow Floating Popup Over Other Apps**
3. (Once on Wi-Fi) Tap **Download AI Brain (~491 MB)** to download `Qwen2.5-0.5B-Instruct (4-bit)` directly into ESLA.
   - *(Tip for offline voice recognition: In Android Settings → System → Languages → On-device recognition, make sure English is downloaded so "Hey ESLA" works even in Airplane Mode.)*
4. Tap **Start 'Hey ESLA' + Floating Orb**.

## Step 3: Try Saying These to ESLA
- *"Hey ESLA, who are you?"*
- *"Hey ESLA, brief me"*
- *"Add buy milk to my to-do list"*
- *"Show my to-dos"*
- *"Remind me in 10 minutes to stretch"*
- *"Add gym at 6 pm to calendar"*
- *"Remember my Wi-Fi password is blue-sky-42"*
- *"What is my Wi-Fi password?"*
- *"Turn on flashlight"* / *"Open YouTube"* / *"What's my battery?"*
