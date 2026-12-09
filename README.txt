STUDY GARDEN — PWA INSTALL PACK

Included:
- manifest.json
- sw.js
- icons/icon-192.png
- icons/icon-512.png

IMPORTANT:
These files are the PWA support files. The deployed index.html must also be connected to them.

1) In the <head> section of index.html, add:
<link rel="manifest" href="./manifest.json">
<meta name="theme-color" content="#FFF2EB">
<link rel="apple-touch-icon" href="./icons/icon-192.png">

2) Before </body> in index.html, add:
<script>
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('./sw.js').catch(console.error);
  });
}
</script>

3) Upload the files to the ROOT of the same GitHub Pages repository:
- manifest.json
- sw.js
- icons/ (folder containing both PNG icons)

Do not delete or replace the existing index.html until its two small code additions have been made.
After GitHub Pages publishes the changes, open the site in Chrome, refresh it, then check Chrome menu > Install app.

NOTE:
This pack does not include a modified index.html yet because the exact deployed index.html needs to be attached here for a safe, complete edit. The existing app source should not be reconstructed or replaced from a different copy.
