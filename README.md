# Oviva-Web

Oviva Health marketing site. It is a static single-page site hosted on Netlify at [ovivahealth.com](https://ovivahealth.com) (Netlify project `ovivahealth`).

The whole site is `index.html`: inline CSS and JavaScript, base64-embedded images, and a Google Fonts stylesheet link. There is no build step. `netlify.toml` sets the publish directory to the repository root so a linked Netlify project deploys this file as-is.

## Waitlist form

The page includes a Netlify Form named `waitlist`. Keep both of these:

- the hidden field `<input type="hidden" name="form-name" value="waitlist">`
- the inline script that cancels the browser submit and `POST`s the form to `/` as `application/x-www-form-urlencoded` (`URLSearchParams` of `FormData`)

Netlify files the submission under the `form-name` value. Removing or renaming that field, or replacing the submit script, drops waitlist sign-ups.

This file is the HTML currently served at ovivahealth.com. Netlify removes a `data-netlify` attribute from the response after detection, so this copy has the hidden `form-name` field and no `data-netlify` attribute. A new deploy only registers the form if the published HTML includes `data-netlify="true"` (or a `netlify` attribute). If submissions stop after linking this repo, add that attribute on the `<form>` and keep the hidden field and the submit script.

## Preview locally

Open `index.html` in a browser, or serve this directory with any static server (for example `python3 -m http.server`). The waitlist request goes to `/` on the Netlify site; a local static server will not record a submission.
