# The Dinner Drama website

Plain pages with no build step. Edit a file, push it to `main`, and GitHub Pages puts it at
https://breecurry.github.io/dinner-drama-legal a minute later. The Cloudflare Worker `dinnerdrama`
(`workers/site` in the app's repo) shows the same pages on our own address.

| Page                  | What it's for                                                               |
| --------------------- | --------------------------------------------------------------------------- |
| `index.html`          | Home, with both store buttons                                               |
| `privacy.html`        | Privacy policy. The app and both stores link here, so the name can't change |
| `support.html`        | Help. The app and the App Store link here, so the name can't change         |
| `terms.html`          | Terms. The app links here                                                   |
| `delete-account.html` | How to delete an account. Google Play asks for this page                    |
| `404.html`            | Shown when a page doesn't exist                                             |

Keep these matching the app when something changes:

- Prices on the home page come from `shared/prices.ts`.
- What the privacy page says is sent and kept has to match the app, Apple's privacy label and Google's data safety form.
  Change the date at the top when you change the words.

The font is Archivo, cut down to the characters we use. Its license is in `archivo-license.txt`.
