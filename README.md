# Chaincalc
Persistent desmos-scientific-like calculator with extra save, load functionality. It is a single `index.html` file with no server; is fully contained
within GitHub. **FORK THIS REPOSITORY BEFORE SYNC**

Features:
- Variables (`r = 4.5`)
- Functions (`f(r) = r^2 + 1`, `sin(x)`, `sqrt(x)`)
- Line references (`$2`, `ans`)
- Comments (`# this is a comment`)
- Degrees/radians, several number formats, fractions, light and dark themes
- Named worksheets saved in your browser, with JSON export and import
- Optional sync across devices through **your own private GitHub repository**

## Sync Setup

Sync needs a GitHub access token, which you paste into the app. Like a password.

> [!WARNING]
> **Host your own copy. Do not paste your token into someone else's hosted Chaincalc fork/page**, including this project's demo if there is one. Whoever controls a page can change its code to read what you type into it.

> [!WARNING]
> **The token is stored unencrypted in your browser's local storage.** All GitHub Pages sites under one account share the same origin (`tinfoika.github.io`), so any other page published there can read it. Only publish code you trust on that account.

> [!CAUTION]
> **Give the token access to the data repository only**, with only the **Contents** permission. Never use a classic token, and never select "All repositories".

Also:

- **Do not use sync on a shared or public computer.**
- **Do not commit your token** to any repository, or put it in a URL, issue or screenshot.
- **Do not store secrets or sensitive data in worksheets.** They are saved as plain JSON. "Private" controls who can see the repository; it does not encrypt it.
- **Connecting uploads every worksheet saved in that browser** to the repository you enter. Check the name first.

## Setup

You need a free GitHub account. You will end up with two repositories:

| Repository | Visibility | Contains |
|---|---|---|
| `chaincalc` | Public | The app (`index.html`) |
| `chaincalc-data` | **Private** | Your worksheets |

On a free account, GitHub Pages works only from public repositories. Your worksheets stay in the private one.

### 1. Make your own copy of the app

Fork this repository, or create a new public repository and add `index.html` to its root. Read the code, or at least know where it came from, before trusting it with a token. If you pull updates later, review what changed.

### 2. Turn on GitHub Pages

In your app repository: **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save. After a minute or so your app is at:

```
https://USERNAME.github.io/chaincalc/
```

### 3. Create the private data repository

Create a new repository named `chaincalc-data`:

- Set it to **Private**.
- Tick **Add a README file**, so the repository is not empty.

### 4. Create the token

Open **Settings** (your account) **→ Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.

| Field | Value |
|---|---|
| Name | `chaincalc` plus the device name |
| Expiration | A date you are comfortable with, such as 90 days |
| Repository access | **Only select repositories** → `chaincalc-data` |
| Repository permissions | **Contents: Read and write** |

GitHub adds read-only **Metadata** access automatically. Grant nothing else. Copy the token, which GitHub shows only once.

Using a separate token for each device lets you revoke one without disturbing the others.

### 5. Connect

1. Open your Pages link.
2. Choose **GitHub sync** in the worksheet list (under ☰ on a phone).
3. Enter `USERNAME/chaincalc-data` and paste the token. Leave the branch blank.
4. Choose **Save and sync**.

Save a worksheet and check that a file appears under `worksheets/` in the data repository. Repeat this step on each device.

## How sync behaves

- It runs when you open the app, save or delete, reconnect to the network, or return to the tab after a short while.
- Only **saved** worksheets sync. Unsaved drafts stay on the device.
- If a worksheet changed in two places, you are asked to keep one version or both. Saving an open worksheet that has since changed elsewhere saves yours as a copy.
- **Deleting a worksheet deletes it on your other devices too.** Earlier versions remain in the data repository's Git history.
- Offline saves stay in the browser and upload later. Clearing browser data before then loses them.

## If a token may be exposed

1. Revoke it at once: **Settings → Developer settings → Personal access tokens**.
2. Check the data repository's commit history for changes you did not make.
3. Create a new token and reconnect.

**Disconnect** in the app removes the token from that browser. It does not revoke it on GitHub, and saved worksheets remain in the browser.

## Troubleshooting

| Message | Fix |
|---|---|
| The token was rejected or has expired | Create a new token and paste it in |
| GitHub refused | Set **Contents** to **Read and write**, or wait if you are rate limited |
| Repository or branch not found | Check the `owner/name` spelling and that the token includes that repository |
| Cannot reach GitHub | Check your connection; saves are kept in the browser |
| No **GitHub sync** button | You are viewing the Claude-hosted version. Use your GitHub Pages copy |

If the repository belongs to an organization, an owner may need to allow or approve fine-grained tokens.
