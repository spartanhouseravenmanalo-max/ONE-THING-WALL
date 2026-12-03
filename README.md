# One Thing Wall (website)

Same wall as the app version, but it runs as a plain website on GitHub Pages, like Resibo. Data lives in Firebase.

## Put it online
1. Create a new GitHub repository (for example `OneThingWall`). Upload `index.html` to it.
2. Settings, Pages, deploy from the main branch. The site is `https://YOUR-USERNAME.github.io/OneThingWall/`.
3. Open the site. It shows a setup page the first time:
   - Firebase, Authentication, Sign-in method: turn on **Anonymous** (keep Google on).
   - Firebase, Firestore, Rules: paste the contents of `firestore.rules` and Publish. It includes your Resibo rules.
   - Paste your `firebaseConfig` (or the Resibo setup link) and save.
4. Open the site with `?facilitator` at the end (`.../OneThingWall/?facilitator`), click **Facilitator sign-in** and sign in with manaloraven0817@gmail.com or spartanhouse.manaloraven@gmail.com. Only those accounts can facilitate. Participant links do not show the sign-in button.
5. Open **Share the join link and QR code** and project the QR code. The link carries the connection details, so participants need no setup and no sign-in.

For a shorter link, put the `firebaseConfig` object into `EMBEDDED_CONFIG` near the top of the script in `index.html`.

## How it works
- Participants are connected silently. They type a name, answer, and never see a sign-in.
- Only you see who wrote and who guessed what. Names are stored in a separate list that only your account can read.
- Activity 2 items are not tied to a name or to the sign-in, so you cannot see who added them in the app.
  The project owner can still open the Firebase console and read the items, but cannot link them to names.
- Steps: Write, Guess, Reveal, Discuss, Cousins. Use **Load sample data** to rehearse and **Reset activity** (click twice) before the real session.
