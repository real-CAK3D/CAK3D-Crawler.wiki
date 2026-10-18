# Google Play setup (for the owner)

One Google service account does three jobs:

- It uploads each release to internal testing automatically.
- It updates the store listing from `store-listing/` (the *Play listing* workflow).
- It lets the server check link codes with Google (Play Integrity and purchases).

You make the key once and paste it into two places yourself. Nobody else ever sees it.

## 1. Make the service account (Google Cloud console)

1. Go to **console.cloud.google.com** and sign in with the Google account that owns the Play Console.
2. At the top, click the project picker, then **New project**. Name it `arachnotes` and click **Create**. Make sure it's selected.
3. Open **APIs & Services → Library**. Search for each of these and click **Enable**:
   - **Google Play Android Developer API**
   - **Google Play Integrity API**
4. Open **IAM & Admin → Service accounts → Create service account**. Name it `arachnotes-play`, then click **Create and continue**. Skip the roles and click **Done**.
5. Click the new service account, open the **Keys** tab, then **Add key → Create new key → JSON → Create**. A `.json` file downloads. This is the key: keep it private.
6. Copy the service account's email address. It looks like `arachnotes-play@arachnotes.iam.gserviceaccount.com`.

## 2. Let it into the Play Console

1. **Play Console → Users and permissions → Invite new users.**
2. Paste the service account's email.
3. Under **App permissions**, add Arachnotes and tick:
   - **View app information (read only)**
   - **View financial data, orders, and cancellation survey responses** (to check purchases)
   - **Release apps to testing tracks** (automatic uploads to internal testing)
   - **Manage store presence** (the Play listing workflow)
4. Click **Invite user**, then **Send invitation**. Service accounts are accepted right away.

## 3. Link the project to Play Integrity

**Play Console → Arachnotes → Test and release → App integrity → Play Integrity API → Link a Cloud project**, then choose `arachnotes`.

## 4. Paste the key in two places

Open the `.json` file in a text editor and copy all of it.

1. **GitHub:** go to the repository, then **Settings → Secrets and variables → Actions → New repository secret**. Name it `PLAY_SERVICE_ACCOUNT_JSON` and paste.
2. **Supabase:** open the project dashboard, then **Edge Functions → Secrets** (or **Project Settings → Edge Functions**). Add a secret named `PLAY_SA_JSON` and paste.

Then delete the `.json` file from your computer and phone, and empty the trash.

## 5. Check that it works

- **Link codes:** install Arachnotes from Google Play (internal testing counts; an APK from GitHub doesn't). Open **Settings → Phone & web → Make a link code**, then enter the code at arachnotes.vercel.app.
- **Listing:** GitHub → **Actions → Play listing → Run workflow**. Tick "Also replace the icon…" to send the pictures too.
- **Releases:** the next `v*` tag uploads its `.aab` to internal testing as a draft.

## Data safety form changes (for link codes and transfers)

**Play Console → Policy and programs → App content → Data safety → Manage.**

- **Financial info → Purchase history:**
  - Collected: yes. Shared: no.
  - Optional: yes, only when you make a link code.
  - Purposes: App functionality, and Fraud prevention, security and compliance.
- **App info and performance → Crash logs:** as set up earlier, for opt-in error reports.
- **Device or other IDs:** the support ID now also goes with link codes.
  - Collected: yes. Shared: no.
  - Purposes: App functionality, and Fraud prevention, security and compliance.
- **Files and docs**, and **App activity → Other user-generated content:**
  - Collected: yes. Shared: no.
  - Optional: yes, only when you make a transfer code.
  - Purpose: App functionality.
  - Transfers are locked on the device and deleted on pickup or after 24 hours. Declaring them is the cautious choice.
- **Is all user data encrypted in transit?** Yes.
- **Can users request deletion?** Yes, at arachnotes-web.vercel.app/data.

The privacy policy already describes all of this, under "Phone & web".
