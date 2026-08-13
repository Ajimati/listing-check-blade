# Listing Scam Check: Laravel package

Fake listing or real landlord?

Scam listings reuse photos of real homes and real agents. Check before you pay a deposit.

This is the Laravel package version of that page. It shows the face search widget from FaceSeek, so visitors can try the check without leaving.

A hosted face-search site, if you want one: https://faceecho.com

## Get it running

- `composer require` this package (or add it as a path repository).
- Set `FACESEEK_REF` in `.env`.
- Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## The snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Notes

A service provider registers two Blade directives, `@faceSearchWidget` and `@aiDetectorWidget`. The referral code comes from config (`FACESEEK_REF`).

- Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.
- Remember to cache config after changing `FACESEEK_REF` in production.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

---
Work in progress; see the roadmap. MIT licensed.
