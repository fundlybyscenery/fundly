# TallyTabby (GitHub Pages + Firebase)
Keep tabs on your money! (formerly Fundly)
1. firebase.google.com > Add project (free Spark plan). Build > Authentication > Get started > enable Email/Password.
2. Build > Firestore Database > Create database (production mode). Rules tab: paste firestore.rules (the two sample emails only matter for old 50/50 partner entries), Publish.
3. Project settings > Your apps > Web (</>) > register app. Copy apiKey, authDomain, projectId, appId into config.js and set OWNER_EMAIL.
4. GitHub: new public repository, upload all files (not the folder) to main. Settings > Pages > Deploy from branch > main / root.
5. Firebase > Authentication > Settings > Authorized domains > add YOURNAME.github.io
6. Open https://YOURNAME.github.io/REPO/ on Android Chrome > menu > Install app.
7. In the Fundly tab, everyone taps Create account (name, email, password). Add friends in Fundly > Friends by showing your QR or entering the code.

## Partner tags
1. Your partner creates a Fundly account and shows you the QR or code (Friends & shared bills > Friends).
2. Open your business account > Partner > + Add partner, then pick the partner or scan the QR.
3. Tap + Share profit or + Tag a bill, choose a shortcut, type the total, adjust the share, then Send tag.
4. Your partner confirms in Friends & shared bills > Partner. Bills stay in their Dues until paid, then you confirm the payment.

## Records sync
Income, expenses, dues, credit and accounts are saved to the signed-in account (Firestore `books`), so they appear on every device. The line at the top of the Accounts screen shows the status. First open the app on the device that already has your records so they upload.
