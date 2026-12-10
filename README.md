# Oviva-Web

Oviva Health marketing site. It is a static single-page site hosted on Netlify at [ovivahealth.com](https://ovivahealth.com) (Netlify project `ovivahealth`).

The whole site is `index.html`: inline CSS and JavaScript, base64-embedded images, and a Google Fonts stylesheet link. There is no build step. `netlify.toml` sets the publish directory to the repository root so a linked Netlify project deploys this file as-is.

## Waitlist form

The page includes a Netlify Form named `waitlist`. The `<form>` has `data-netlify="true"` and `netlify-honeypot="bot-field"` so Netlify detects it at deploy time and treats `bot-field` as the honeypot. Keep both of these as well:

- the hidden field `<input type="hidden" name="form-name" value="waitlist">`
- the inline script that cancels the browser submit and `POST`s the form to `/` as `application/x-www-form-urlencoded` (`URLSearchParams` of `FormData`)

Netlify files the submission under the `form-name` value. Removing `data-netlify`, the honeypot attribute, that hidden field, or the submit script drops waitlist sign-ups. Netlify strips `data-netlify` from the response it serves after detection; the attribute still has to stay in this file.

## Preview locally

Open `index.html` in a browser, or serve this directory with any static server (for example `python3 -m http.server`). The waitlist request goes to `/` on the Netlify site; a local static server will not record a submission.
