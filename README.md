# shopify-signup-fraud

## Use it when

You run a site for fintech and marketplace teams and want a face search or detector right on the page: A blog post series about fake sign-ups, with a detector demo.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

## Quick start

- Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- Create a page and pick the `face-check` template.
- Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Also worth a look

Everything here runs locally; if you want a hosted search API instead, start at https://www.faceseek.online/resources#api.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT licensed. A working starting point rather than a finished product.
