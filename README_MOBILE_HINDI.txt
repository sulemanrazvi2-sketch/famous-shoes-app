FAMOUS SHOES V8 – APK CLOUD BUILD (MOBILE-ONLY GUIDE)

This package is NOT an APK. It contains the app and a GitHub Actions workflow that can build an installable DEBUG APK in GitHub's cloud, without a computer.

IMPORTANT:
- You need a GitHub account and internet access.
- The APK produced is a DEBUG/test APK for installation on your Android phone. It is not a Play Store release.
- Keep your existing V8 JSON backup before installing/updating anything.
- The app uses local browser/app storage. Keep downloading JSON backups.

STEPS USING YOUR PHONE:
1. Sign in to https://github.com (create a free account if needed).
2. Create a new repository named famous-shoes-app. Choose Public or Private.
3. On the repository page choose Add file -> Upload files.
4. Extract this ZIP on your phone first. Upload all files and folders inside this ZIP, including the hidden .github folder. If your file manager hides .github, enable Show hidden files. Upload the files into the repository root, not inside another folder.
5. Commit the upload.
6. Open the repository's Actions tab.
7. Select "Build Famous Shoes APK" on the left, press "Run workflow", then confirm.
8. Wait for the workflow to finish with a green check.
9. Open that completed run, scroll to Artifacts, and download "famous-shoes-debug-apk".
10. Extract the downloaded artifact ZIP. Tap app-debug.apk and allow installation from this source if Android asks.

TROUBLESHOOTING:
- If Actions is disabled, open repository Settings -> Actions -> General and allow actions.
- If the .github folder was not uploaded, the workflow will not appear. Upload it again with hidden files visible.
- If the build fails, send a screenshot of the red error in Actions.

This workflow creates the Android wrapper from the included www files. It does not need Android Studio on your phone.
