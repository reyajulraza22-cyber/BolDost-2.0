# BolDost 2.0 — Live Voice Room starter

This update adds a real LiveKit client connection flow, speaker/listener role selection, microphone mute/unmute, remote audio playback, and a 20-seat speaker UI.

## Important: what is and isn't live yet
- The mobile app now calls a token backend and joins a LiveKit room when the backend is configured.
- Speaker tokens can publish audio; listener tokens can only subscribe.
- The backend includes a basic 20-speaker count check. It is **not race-safe** under simultaneous join requests; use an atomic Redis/database seat reservation before production.
- Gifts, chat, login, user accounts, moderation/raise-hand approval, and persistent room discovery are UI/product work still to be implemented.
- This ZIP is source code, not an installable APK. I have not built or tested it on a physical Android device.

## 1. Create a LiveKit project
Create a LiveKit Cloud project (or operate your own LiveKit server). Copy its WebSocket URL, API key and API secret. Never put the API secret in the mobile app.

## 2. Run the backend
```bash
cd backend
cp .env.example .env
# Fill LIVEKIT_URL, LIVEKIT_API_KEY and LIVEKIT_API_SECRET
npm install
npm start
```
Deploy this backend on a public HTTPS host. The app needs to reach it from the phone.

## 3. Connect the mobile app to the backend
Edit `mobile/App.js` and replace:
```js
const TOKEN_ENDPOINT = 'https://YOUR-BACKEND.example.com/token';
```
with your deployed backend URL plus `/token`.

## 4. Build Android
Install Node.js LTS and Android Studio, then:
```bash
cd mobile
npm install
npx expo prebuild
npx expo run:android
```
For a distributable APK, configure Android signing and create a release build with the appropriate Expo/EAS or Gradle workflow.

## Android application ID
`com.boldost.two`

## Production checklist
- Use HTTPS, authentication and rate limiting on `/token`.
- Verify the user's room role on the backend; never trust client-provided role alone.
- Implement atomic 20-seat reservations and release seats on disconnect.
- Add LiveKit webhooks to clean up reservations.
- Add report/block/moderation and privacy policy flows.
- Test microphone permission, Bluetooth routing, background audio and reconnect behavior on real Android devices.
