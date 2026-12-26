# Honest Cars – partners app

Web app on GitHub Pages + Firebase (login and data), with an Android APK built by GitHub Actions. Same setup as Munajat.

- **Ejaz** (ADMIN_EMAIL): adds, edits and deletes everything.
- **Shakeel and Mushtaq**: sign in and view only.

## 1. Firebase (new project)
1. console.firebase.google.com > Add project > name it `honest-cars` (Analytics not needed).
2. **Authentication** > Get started > Email/Password > Enable.
3. Authentication > Users > **Add user** three times: your email, Shakeel's and Mushtaq's, each with a password you give them.
4. Authentication > Settings > **User actions** > untick "Enable create (sign-up)", so nobody else can make an account.
5. Authentication > Settings > **Authorized domains** > Add `ejaz-ihsan.github.io`.
6. **Firestore Database** > Create database > Production mode > region `asia-south1` (Mumbai).
7. Firestore > **Rules**: paste `firestore.rules`, replace the 3 example emails with the real ones (small letters), Publish.
8. Project settings (gear) > Your apps > Web `</>` > register "honest-cars" > copy the `firebaseConfig` values into `config.js`, and put your email in `ADMIN_EMAIL`.

## 2. GitHub
1. Create a **public** repo `ejaz-ihsan/honest-cars` (Pages is free only for public repos; your money data stays in Firebase, not in the repo).
2. Upload all files from this folder (Add file > Upload files). **Never upload `honest-cars-data.json`.**
3. The workflow file is in a hidden folder. If it didn't upload: Add file > Create new file > name `.github/workflows/android.yml` > paste its contents > Commit.
4. Settings > Pages > Source: Deploy from a branch > `main` / root > Save.
5. After 1–2 minutes the app is at **https://ejaz-ihsan.github.io/honest-cars/**

## 3. Move your data in (one time)
Open https://ejaz-ihsan.github.io/honest-cars/import.html, sign in as Ejaz, choose `honest-cars-data.json`, tap Import.

## 4. Android APK
Repo > **Actions** > "Build Android APK" > Run workflow. When it finishes (~5 min) open the run > Artifacts > download `HonestCars-apk`, unzip, send `app-debug.apk` to phones and install (allow "install unknown apps"). The APK opens the live site, so app updates on GitHub reach the APK without reinstalling.

## Updating the app later
Replace `index.html` on GitHub. The web app and the APK pick it up on next open.
