# Church QR Code Site

Live address: https://dev3zini.github.io/church-qr/

## One-time setup
1. On github.com create an empty PUBLIC repo named `church-qr` (no README).
2. Push this folder (see commands given in chat).
3. Repo > Settings > Pages > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` > Save.
4. After ~1 minute open the live address, then open `qr.html` locally, click Generate, then Print.
   Put the printed QR code on bulletins, banners and pews. It never changes.

## Every week
Replace these three files in `pdfs/` (keep the exact names), then:

    git add pdfs && git commit -m "Update materials" && git push

Or upload them via the github.com web page (Add file > Upload files). The site updates in about a minute.

- pdfs/order-of-service.pdf
- pdfs/choir-lyrics.pdf
- pdfs/lesson-note.pdf
