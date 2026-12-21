# NEXCHAT

NEXCHAT is a no-build, static, real-time one-to-one chat app. It uses Firebase Authentication, Cloud Firestore, and browser WebRTC. The Firebase web configuration is intentionally blank until you add your own project values. There is no social authentication, advertising, sample data, file storage, or Cloud Functions.

## Set up Firebase

1. Open the [Firebase Console](https://console.firebase.google.com/) and create a Firebase project. The free Spark plan is sufficient for the features in this repository.
2. In **Project settings**, add a **Web app** to the project. Registering the app does not require adding a hosting product.
3. In the new web app's Firebase configuration, copy `apiKey`, `authDomain`, `projectId`, and `appId`. In `index.html`, replace the four empty strings in the clearly marked `NEXCHAT_FIREBASE_CONFIG` object near the top of the file. Keep those four property names and do not add server credentials.
4. Open **Authentication > Sign-in method**, enable **Email/Password**, and save. This provider is used only as Firebase's account mechanism. NEXCHAT generates a private internal sign-in identifier from each phone number; it is never displayed or requested from the user. People log in and sign up with a 10-digit mobile number and password; a display name is needed when creating an account.
5. In **Authentication > Settings > Authorized domains**, add `<username>.github.io` (for this repository, `queenchintu103-cmd.github.io`). Keep any Firebase-provided domains already present.
6. Open **Firestore Database**, choose **Create database**, select **production mode**, and choose a location. After the database is created, open the **Rules** tab, replace its contents with the full contents of [`firestore.rules`](firestore.rules), and publish the rules. Do this before using the app.

## Publish on GitHub Pages

1. Push or merge the files to the repository's `main` branch. The workflow at `.github/workflows/pages.yml` deploys the repository root on every push to `main`.
2. In the GitHub repository, open **Settings > Pages**. Set **Build and deployment > Source** to **GitHub Actions**.
3. Open the **Actions** tab and wait for **Deploy NEXCHAT to GitHub Pages** to finish successfully.
4. Visit `https://queenchintu103-cmd.github.io/NEXCHAT/`. The general URL format is `https://<username>.github.io/<repository-name>/`.

## Notes

- The admin phone number is `8797351159`. It always has a blue tick; only its account can grant or remove other verification ticks.
- Phone numbers are account names, not carrier-verified identities. Because sign-up uses no phone verification, create the `8797351159` account yourself before sharing the site; the first account created for any number owns that login.
- User profiles are readable by authenticated NEXCHAT users so chats can display names, photos, and presence. The Firestore rules restrict profile changes to the matching phone account and restrict chat/message/call access to the chat participants.
- Chat photos are resized in the browser and stored as JPEG data URLs in message documents. Short audio recordings are also stored in message documents. Nothing is uploaded to Firebase Storage.
- Calls need HTTPS and microphone/camera permission. Firestore carries call setup and ICE signaling; WebRTC media is peer-to-peer.
- Firebase usage is subject to Spark plan limits and Firebase's own quotas. This static app cannot bypass those limits.
