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
| `PLAY_REPORTS_BUCKET` | See below | Installs, active devices, purchases, ratings, crashes |
| `GITHUB_TOKEN` | See below | Actions minutes (and builds once the repository is private) |
| `VERCEL_TOKEN` | See below | Deploy status for the app and the website |
| `SUPABASE_ACCESS_TOKEN` | See below | Request counts and project status |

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

### SUPABASE_ACCESS_TOKEN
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
