# Fundly (GitHub Pages + Firebase)
1. firebase.google.com > Add project (free Spark plan). Build > Authentication > Get started > enable Email/Password.
2. Build > Firestore Database > Create database (production mode). Rules tab: paste firestore.rules (replace the two sample emails with the owner and partner emails, lowercase, only needed for the Piso/Internet Shop partner feature), Publish.
3. Project settings > Your apps > Web (</>) > register app. Copy apiKey, authDomain, projectId, appId into config.js and set OWNER_EMAIL.
4. GitHub: new public repository, upload all files (not the folder) to main. Settings > Pages > Deploy from branch > main / root.
5. Firebase > Authentication > Settings > Authorized domains > add YOURNAME.github.io
6. Open https://YOURNAME.github.io/REPO/ on Android Chrome > menu > Install app.
7. In the Fundly tab, everyone taps Create account (name, email, password). Add friends in Fundly > Friends by showing your QR or entering the code.
