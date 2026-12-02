# Studio 808 — Brand Hub

A static brand hub site for Studio 808, a fictional streetwear label and creative studio with Chicago and California roots (BUS 4625 team project).

**Features:** apparel drop gallery with filters · downloadable logo kit with a SHA-256 checksum · client vault (planned) · project request form (Formspree) with spam protection · team contacts · mobile-friendly layout.

**Stack:** HTML, CSS, and JavaScript, hosted on GitHub Pages. Formspree handles form submissions. A Google Drive client vault is planned. Everything is on a free tier.

---

## 1. Put the site online (GitHub Pages)

1. Create a new **public** repository on GitHub, e.g. `studio-808`.
2. Upload everything in this folder (keep the folder structure) and commit.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Wait about a minute. The site will be at `https://<your-username>.github.io/studio-808/`.
5. On the same page, check **Enforce HTTPS**.

## 2. Connect the project request form (Formspree)

1. Sign up at formspree.io using the team email that should get the requests.
2. Click **New Form** and name it "Studio 808 project requests".
3. Copy the form ID, which is the part after `/f/` in the endpoint (e.g. `xyzabcd`).
4. In `work-with-us.html`, replace `YOUR_FORM_ID` in the form's `action` with your form ID.
5. If your Formspree plan offers it, add your GitHub Pages URL under **Restrict to Domain** in the form settings so other sites can't use your form.
6. Send a test request from the live site and confirm the email arrives. The first submission may ask you to confirm the form.

Until step 4 is done, the form runs in **demo mode**: validation works but nothing is sent.

## 3. Set up the client vault (Google Drive) — planned for later

1. In Google Drive, create a folder called "Studio 808 Client Vault".
2. Click **Share** and keep **General access** set to **Restricted** (never "Anyone with the link").
3. Add each approved client's Google account as a **Viewer**. Only team members get **Editor**.
4. In `logo-kit.html`, change the "Client vault (coming soon)" box: remove "(coming soon)" and add a button that links to the folder, for example:
   `<a class="btn btn-light" href="YOUR_FOLDER_LINK" target="_blank" rel="noopener noreferrer">Open the client vault</a>`
5. When a project ends, remove that client's access. The vault isn't part of the public repo, so unreleased work never ends up on GitHub.

## 4. Swap in real content

| What | Where | How |
|---|---|---|
| Product photos | `assets/gallery/` | Replace each `.jpg` with a photo that has the **same file name**. Use portrait 4:5 photos (e.g. 800×1000 px) under 300 KB. |
| Item names | `drops.html` (and the 3 "Latest Drop" items in `index.html`) | Edit the `alt` text and the item name under each photo. |
| Logos | `assets/logo/` | Replace the SVGs and keep the same file names. |
| Team emails | `contact.html` | Replace the example emails with real ones. |

## 5. Update the logo kit (versioning and checksum)

When the logo changes:

1. Build a new ZIP and give it a new version number, e.g. `studio808-logo-kit-v1.1.zip`, plus a `CHANGELOG.txt` entry.
2. Get its fingerprint:
   - Mac: `shasum -a 256 studio808-logo-kit-v1.1.zip`
   - Windows: `certutil -hashfile studio808-logo-kit-v1.1.zip SHA256`
3. Update the download link, version, and the fingerprint in `logo-kit.html`, and update `assets/kits/SHA256SUMS.txt`.

The checksum lets clients confirm the file they downloaded is the official, unchanged version.

## 6. Security checklist

- [x] HTTPS enforced (GitHub Pages setting)
- [x] Content Security Policy at the top of every page, so only our files, Google Fonts, and Formspree can load
- [x] No inline scripts or styles, so the policy can block injected code
- [x] Form spam protection: hidden honeypot field (`_gotcha`) plus Formspree's server-side filtering
- [x] Form input limits (required fields, email/URL formats, max lengths) checked in the browser. Formspree checks again on its server.
- [x] Consent checkbox and plain-language privacy note on the form
- [x] External links open with `rel="noopener noreferrer"`
- [x] SHA-256 checksum published for the logo kit
- [ ] Client vault set up with Google account access control (least privilege: clients are Viewers only) — planned
- [x] No passwords, API keys, or private files in the repository
- [ ] Formspree **Restrict to Domain** turned on after deploying (if your plan offers it)
- [ ] Vault access reviewed and old clients removed at the end of each project

## File structure

```
index.html              Home: intro, latest drop, links to every page
drops.html              Apparel drop gallery with filters
logo-kit.html           Logo kit download, checksum, colors, fonts, logo rules, client vault
work-with-us.html       Project request form (Formspree)
contact.html            Team and contact info
404.html                Shown when someone opens a page that doesn't exist
css/style.css           Brand styles and responsive layout
js/main.js              Mobile menu, drop filters, form submission
assets/logo/            Naomie's logos (navy + cream) and the style sheet PDF
assets/gallery/         Product photos (placeholders until Naomie sends real ones)
assets/kits/            Logo kit ZIP + SHA256SUMS.txt
assets/img/             Favicon
```

*Studio 808 is a fictional brand made for BUS 4625 at Seattle Pacific University.*
