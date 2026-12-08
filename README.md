# Budget Log: shared version on Firebase (free, no server at home)

Each phone keeps its own copy and syncs through Google's Firebase. You both see the same entries from
anywhere, with no VPN and no server to look after. The app stays on GitHub Pages like before.

Firebase's free plan (Spark) needs no payment method. Its daily limits (50,000 reads, 20,000 writes) are far
above what two people logging expenses will use.

Time needed: about 20 minutes. You need a Google account and the GitHub site you used before.

## Part 1: Create the Firebase project

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. **Create a project** (or "Add project"). Name it anything, for example `budget-log`. Turn **off** Google Analytics. Create.
3. **Turn on sign-in.** Left menu: **Build > Authentication > Get started > Sign-in method > Email/Password > Enable > Save.**
   (If you see "Enable create (sign-up)" in Settings > User actions, you can untick it. Optional.)
4. **Make the two accounts.** Authentication > **Users > Add user**. Make one for you and one for your partner.
   The emails can be made up, for example `you@budgetlog.app` and `partner@budgetlog.app`. They are only used as
   sign-in names, so nothing is ever sent to them (you cannot reset the password by email, so write the passwords down).
   Use a long password for each.
5. **Create the database.** **Build > Firestore Database > Create database.** Choose the **Standard** edition, a
   location near you (for the Philippines, `asia-southeast1` Singapore is the closest), and **production mode**.
   The location cannot be changed later.
6. **Lock it to the two accounts.** Firestore Database > **Rules** tab. Delete what is there and paste the contents of
   `firestore.rules` from this folder. Replace the two example emails with your two emails, exactly. Click **Publish**.
   This step matters: it is what keeps everyone else out.

## Part 2: Copy two values into the app

1. Click the gear next to "Project Overview" > **Project settings > General**.
2. Scroll to **Your apps** and click the web icon `</>`. Give it any nickname. **Don't** tick Firebase Hosting. Register app.
3. You'll see a block of code with `apiKey: "..."` and `projectId: "..."`. Copy those two values.
4. Open `config.js` from this folder in a text editor and paste them between the quotes:

   ```
   window.FIREBASE = {
     apiKey: "AIza...",
     projectId: "budget-log-12345"
   };
   ```

   These two values are not secrets. They only say where your project is. The rules and passwords protect the data.

## Part 3: Put the app on GitHub Pages

Do it the same way as the last time, in the same repository: upload **all** the files from this folder (`index.html`,
`config.js`, `sw.js`, `manifest.webmanifest`, and the `icons` folder), replacing the old ones. Wait a minute or two
for the page to rebuild.

Because the web address stays the same, the entries already saved on your iPhone stay there and are uploaded the
first time you sign in.

## Part 4: Sign in on each phone

1. Open the site on your iPhone (close and reopen the Home Screen app a couple of times so it picks up the update).
2. A "Sign in" box appears. Enter your email and password from Part 1.
3. Under the title you should see **Synced ✓**. Do the same on your partner's phone with her account.
4. Try it: add an entry on one phone, wait a few seconds, then reopen the app on the other phone. It should appear.

## How it behaves

* Entries are saved on the phone first, so logging works with no signal. They sync when the phone is online.
* The app syncs when you open it, after each change, and every 30 seconds while it's open.
* If you both edit the same entry, the later edit wins. Deleting is shared. "Copied" marks, your Items list
  and the People list are all shared too.
* If you get "This account isn't allowed", the email in the Firestore rules doesn't match the account's email.
* Settings has "Sign out of sync on this phone". Settings > Download backup (JSON) still works. Do it now and then.
* To stop the sync, change the Firestore rules to `allow read, write: if false;` or delete the project.

## Not tested

I tested the sync logic against a stand-in for Firebase on my side. I have not tried it on a real Firebase project,
so if a step in the console looks different from what I describe (Google changes these screens), tell me what you
see and I'll adjust.
