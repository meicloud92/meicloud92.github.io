# 上海小旅行 Shanghai Trip

Single-file, mobile-first trip site. Works as-is on GitHub Pages.

## Deploy
1. Create a GitHub repo and upload `index.html`.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Open `https://<user>.github.io/<repo>/`.

Without any setup, data is saved in each person's own browser only.

## Share with travel companions (free, optional)
1. Go to https://console.firebase.google.com → create a project (no Analytics needed).
2. Build → Firestore Database → Create database (production mode).
3. Rules tab → paste, then Publish:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /trips/{tripId}/{document=**} {
      allow read, write: if true;
    }
  }
}
```
4. Project settings → Your apps → Web (`</>`) → copy the config values into `FB_CONFIG` near the bottom of `index.html`.
5. Change `TRIP_ID` to a long random string. Anyone with the site link can read and edit, so keep the link and ID among your group.
6. Commit. Everyone opening the Pages link now sees the same itinerary, expenses, hotel, flights and checklist.
