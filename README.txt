MY ACCOUNTS - APK BUILD (no coding needed)
1. Create a free account at github.com and click New repository (name: my-accounts, Public or Private).
2. On the new repository page click "uploading an existing file", and drag in EVERYTHING from this folder
   (www folder, package.json, capacitor.config.json, .gitignore, README.txt).
   The hidden folder ".github" must also be uploaded: easiest is to upload the ZIP's contents by
   dragging the extracted folder (including .github). If .github is missing, use
   Add file > Create new file, name it  .github/workflows/build.yml  and paste build.yml's text.
3. Open the Actions tab > "Build APK" > Run workflow (it also runs automatically after upload). Wait ~5-8 minutes.
4. Open the finished run > Artifacts > MyAccounts-apk (zip). Unzip it to get app-debug.apk.
5. Send app-debug.apk to your phone, tap it, and allow "Install unknown apps" when asked.
Data is stored inside the app on your phone. Use Settings > Backup inside the app to copy your data safely.
