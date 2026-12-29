# MacFit: free hosted version

MacFit as its own website that you install on your Android phone. Everyone signs in with email and sees only their own data.

- **Hosting:** GitHub Pages (free)
- **Login and data:** Firebase Authentication and Firestore, Spark plan (free, no card)
- **Label scanning:** Google Gemini API, free tier. Each person pastes their own key in the app, and it stays on their device.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `firebase-config.js` | Your Firebase project's web config. Paste it in during step 1. |
| `firestore.rules` | Security rules: each login can read and write only its own data |
| `manifest.webmanifest`, `icon-*.png`, `sw.js` | Make it installable on Android and let it open offline |

## 1. Firebase (about 10 minutes)

1. Go to https://console.firebase.google.com, choose **Create a project** and name it `macfit`. You can turn off Google Analytics.
2. In the left menu, open **Security > Authentication** and press **Get started**. On the **Sign-in method** tab, choose **Email/Password**, turn it on and save.
3. In the left menu, open **Databases & Storage > Firestore** and press **Create database**. Choose a location near you and start in **production mode**.
4. In Firestore, open the **Rules** tab, replace everything with the contents of `firestore.rules`, then press **Publish**.
5. Go back to the project overview page (the project name at the top of the left menu) and press the **Web** button (`</>`) to add a web app. Name it `macfit` and leave Hosting unticked. Firebase then shows a `firebaseConfig` block. Copy its values into `firebase-config.js`. You can find it again later under the gear icon > **Project settings** > **Your apps**.

Firebase moves its menus around from time to time. If a name doesn't match, use the search bar at the top of the console.

The config values are meant to be public. The rules from step 4 are what keep each person's data private.

## 2. GitHub Pages (about 5 minutes)

1. Create a new **public** repository on GitHub, for example `macfit`.
2. Upload every file in this folder.
3. Go to **Settings > Pages**, set the source to **Deploy from a branch** and choose `main` / root. After about a minute the site is live at `https://YOUR-NAME.github.io/macfit/`.
4. In Firebase, go to **Security > Authentication > Settings > Authorized domains**, choose **Add domain** and enter `YOUR-NAME.github.io`.

## 3. On your phone

1. Open the site in Chrome and create your account.
2. Use Chrome's menu and choose **Add to Home screen** (or **Install app**).
3. For label scanning: get a free key at https://aistudio.google.com/apikey, then paste it in **Goals > Label scanning**.
4. To bring your data over from the Claude version: open that version, go to **Goals > Copy my data**, then paste it in **Goals > Import or back up** in the new app.

## Notes

- Anyone with the link can create an account, and each account sees only its own data.
- The code is public, so nothing personal or secret is stored in it.
- On Gemini's free tier, Google may use the label photos to improve its products.
- Gemini model names change over time. The app uses `gemini-flash-latest`, which you can change in Goals.
