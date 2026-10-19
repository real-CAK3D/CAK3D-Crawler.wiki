# Owner dashboard (for the owner only)

A private screen inside the Arachnotes app that shows:
- **Google Play:** installs, active devices, purchases, ratings, reviews and crashes.
- **GitHub:** builds and release downloads.
- **Vercel:** deploys.
- **Supabase:** database size, error reports, forum posts, link codes and transfers.
- **Messages with Claude.**

Bars turn yellow at 75% of a free limit and red at 90%. Every card has a link to sign in to that service.

## Opening it

**Settings → Help & support**, then tap the version line at the bottom **7 times** quickly. Enter your passphrase. It only works on the phone whose support ID is in `OWNER_DEVICES`. After 5 wrong tries from one place, it locks for an hour. A sign-in lasts 30 days on that phone. **Sign out** ends it.

## Setting it up

All of these go in Supabase → Project → **Edge Functions → Secrets** (supabase.com/dashboard/project/gepkziwvlczkwernhtjm/functions/secrets). Never paste them into a chat.

| Secret | What to put | Needed for |
|---|---|---|
| `OWNER_PASSPHRASE` | A passphrase only you know. A few random words is best. | Signing in (required) |
| `OWNER_DEVICES` | Your phone's support ID, from Settings → Help & support (looks like `AN-7K3Q-9XWD-2M4P`). Several IDs can be separated by commas. | Signing in (required) |
| `PLAY_SA_JSON` | Already set: the Google service account key | Reviews; installs and sales with the bucket below |
| `PLAY_DEVELOPER_ID` | The long number in your Play Console address (`play.google.com/console/u/0/developers/`**this number**`/…`) | Installs, active devices, purchases, ratings, crashes |
| `PLAY_REPORTS_BUCKET` | Instead of the developer ID, if you find it: the Cloud Storage URI from Download reports | The same |
| `GITHUB_TOKEN` | See below | Actions minutes (and builds once the repository is private) |
| `VERCEL_TOKEN` | See below | Deploy status for the app and the website |
| `ARACHNOTES_SUPABASE_ACCESS_TOKEN` | See below (Supabase won't save names starting with SUPABASE_) | Request counts and project status |
| `GITHUB_ACTIONS_TOKEN` | See below | The release buttons |

### PLAY_REPORTS_BUCKET
1. Play Console → **Download reports → Statistics**.
2. Click **Copy Cloud Storage URI**. It looks like `gs://pubsite_prod_rev_01234567890987654321/stats/installs/`.
3. Paste the whole thing as the value. The dashboard keeps only the bucket name.

The service account already has "View app information and download bulk reports", so it can read the reports. Google takes up to a day to give it access, and reports appear a day or two after the app has users.

### GITHUB_TOKEN (read-only)
1. github.com → your picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name it `arachnotes-dashboard` and set an expiry of a year.
3. Under **Repository access**, choose **Only select repositories → CAK3D-Crawler**.
4. Under **Repository permissions**, set **Actions: Read-only**, **Contents: Read-only** and **Metadata: Read-only**.
5. Under **Account permissions**, set **Plan: Read-only**. This is for Actions minutes.
6. Click **Generate token**, copy it, and paste it as the secret.

### VERCEL_TOKEN
1. vercel.com → your picture → **Account Settings → Tokens → Create**.
2. Name it `arachnotes-dashboard`, set the scope to your account and the expiry to a year, then create it.
3. Copy it and paste it as the secret.

Vercel tokens can't be read-only. The dashboard only reads deploys, but keep the token private.

### GITHUB_ACTIONS_TOKEN (for the release buttons)
Like GITHUB_TOKEN, but under **Repository permissions** set **Actions: Read and write** (plus Metadata: Read-only). Save it as `GITHUB_ACTIONS_TOKEN`. It lets the dashboard start the Play listing workflow and re-run failed builds.

### ARACHNOTES_SUPABASE_ACCESS_TOKEN
1. supabase.com → your picture → **Account preferences → Access Tokens → Generate new token**.
2. Name it `arachnotes-dashboard`.
3. Copy it and paste it as the secret.

It has full access to your Supabase account, so keep it private. The dashboard only reads the project's status and request counts.

## Messages with Claude

Type in **Messages with Claude** and press Send.
- **While Claude's session is open** on your computer, it checks about every 45 seconds. It sees new messages and new error reports, and answers in the same thread.
- **Otherwise**, messages wait. Ask Claude to "check the dashboard messages" next time.
- Messages are deleted after 180 days.

## What it can't show
- **Vercel usage:** Vercel's API doesn't share free-plan usage. Use the **Usage** link on the Vercel card.
- **Supabase egress and storage limits:** the dashboard shows database size against the free 500 MB. For the rest, use the **Usage** link on the Supabase card.

## The tabs (v1.20)

- **Overview:** a health check (web app, website, database, Wikipedia, the reader service), Google Play, problems, Supabase, GitHub builds and Vercel.
- **Charts:** people using it each day (Android and web), new people, Play installs, errors and reports, forum posts, link codes and web visitors over 30, 90 or 365 days, the versions in use, and lifetime totals.
- **Support:** issue reports (with the settings they sent, an email reply link, your notes and a status), error reports (with where in the code, how often and which versions; mark them fixed), Play Store reviews (reply right there), and data-deletion requests.
- **Forum:** every post including hidden and reported ones; change the status, write a developer note, pin it, clear reports, hide replies, and reply as CAK3D_Creations.
- **Users:** look up a support ID (versions, days used, reports, errors, linked browsers, link codes, waiting fixes); unlink their browsers; reset the free web uses on the network you're on.
- **Fixes & switches:** send a fix to one user or everyone (reset settings, change a setting, unlock or remove purchases, show a message) and see who picked it up; switch features off for everyone if something breaks (lookups, link codes, transfers, the on-device AI download, error reports); show an announcement to everyone.
- **Releases:** check the Play connection, roll out the internal testing draft, copy it to closed testing, send the store listing and pictures, and re-run a failed build.
- **Messages:** talk to Claude.

Anything that changes something asks for a second tap first. The tab badges count what needs you: open reports, errors and deletion requests, and reported forum posts.

## The support inbox (v1.21)

arachnotes-app@yahoo.com is a Yahoo **disposable address**: its mail arrives in your main Yahoo mailbox. The **Inbox** tab shows the newest emails sent to that address, copied every 15 minutes.
- Only email sent **to arachnotes-app@yahoo.com** is ever read. The rest of your mailbox is never fetched.
- It's read-only: nothing is marked read, moved or deleted in Yahoo.
- Each email gets a tag: **Issue**, **Idea**, **Question**, **Purchase**, **My data** or **Other**. Tap a tag at the top to show only those.
- **Reply** opens your own email app with the address and subject filled in.
- **Mark done** keeps track of what you've answered.
- Claude can read the copies too, so you can ask it what came in or to draft replies.

### How emails get tagged

The app (Settings → Help & support → **Email us**) and the website's email links fill in the subject with a tag, like `[Arachnotes Issue] `. The app also adds the person's support ID. Emails without a tag get a best guess from their words.

| Button | Subject starts with |
|---|---|
| A problem | `[Arachnotes Issue]` |
| An idea | `[Arachnotes Idea]` |
| A question | `[Arachnotes Question]` |
| A purchase | `[Arachnotes Purchase]` |
| My data | `[Arachnotes Data]` |

### Sorting them in Yahoo

Yahoo Mail on a computer: the gear → **More settings** → **Filters** → **Add new filters**. Make these, in this order (Yahoo runs the first one that matches):

| Filter name | Rule | Move to folder (make it with "New folder") |
|---|---|---|
| Arachnotes issues | Subject **contains** `[Arachnotes Issue]` | `Arachnotes Issues` |
| Arachnotes ideas | Subject **contains** `[Arachnotes Idea]` | `Arachnotes Ideas` |
| Arachnotes data | Subject **contains** `[Arachnotes Data]` | `Arachnotes Data` |
| Arachnotes everything else | To/Cc **contains** `arachnotes-app@yahoo.com` | `Arachnotes` |

Start each folder name with **Arachnotes** so the dashboard keeps finding the mail after Yahoo moves it. You'll see the folders in the Yahoo sidebar with an unread count each.

### Setting it up

1. Sign in to **Yahoo Mail** with your **main** Yahoo account (the one the disposable address belongs to). Click your name, then **Account info** → **Account security**.
2. Turn on **2-step verification** if Yahoo asks for it (app passwords need it).
3. Click **Generate app password** (or "Manage app passwords"), name it `arachnotes`, then click **Generate**. Copy the password it shows. You won't see it again.
4. In Supabase secrets, add:
   - `YAHOO_EMAIL`: your **main** Yahoo address (not the disposable one)
   - `YAHOO_APP_PASSWORD`: the app password
5. Within 15 minutes the Inbox tab fills in.

An app password only lets a program read mail. It can't sign in to your Yahoo account or change it. To cut access off, delete the app password in Yahoo.
