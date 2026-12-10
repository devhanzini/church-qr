# Church QR Code Site

Live address: https://dev3zini.github.io/church-qr/

## One-time setup
1. On github.com create an empty PUBLIC repo named `church-qr` (no README).
2. Push this folder (see commands given in chat).
3. Repo > Settings > Pages > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` > Save.
4. After ~1 minute open the live address, then open `qr.html` locally, click Generate, then Print.
   Put the printed QR code on bulletins, banners and pews. It never changes.

## Every week (from any browser, no git needed)
Open https://devhanzini.github.io/church-qr/admin.html, choose the files, tap **Upload**.
The site updates in 1–2 minutes. Upload only the files that changed.
To remove a file, tap its "Delete from website" button; its card disappears from the home page.

- Order of Service (PDF) -> pdfs/order-of-service.pdf
- Choir Lyrics (PDF) -> pdfs/choir-lyrics.pdf
- Pastor's Message (MP3) -> audio/pastor-message.mp3 (the audio card appears on the home page once this exists)

### One-time: create the access token the admin page needs
1. github.com > your profile picture > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token.
2. Repository access: "Only select repositories" > `church-qr`.
3. Permissions > Repository permissions > **Contents: Read and write**. Nothing else.
4. Generate, copy it, paste it into the admin page. The browser remembers it.
   Anyone with this token can change the site, so only give it to people who upload materials.

You can still update the site the old way (git push, or github.com > Add file > Upload files).
