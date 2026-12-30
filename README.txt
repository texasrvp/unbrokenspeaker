UNBROKENSPEAKER.COM: HOW TO PUT IT LIVE ON NETLIFY

1. Put the site online
   - Go to app.netlify.com > Add new site > Deploy manually.
   - Drag this whole unbrokenspeaker folder (unzipped) onto the page.
   - Netlify gives you a temporary address like something.netlify.app. Open it and check it.

2. Turn on the booking form
   - In the site: Forms > Enable form detection, then redeploy (drag the folder again).
   - Forms > Form notifications > Add notification > Email notification.
     Pick the "booking" form and enter the email where you want requests.
   - Send yourself a test request from the live site.

3. Connect your domain
   - Domain management > Add a domain > unbrokenspeaker.com.
   - Easiest: use Netlify DNS. Netlify shows four name servers (dns1.p0X.nsone.net).
     Paste those into your registrar's name server settings.
   - At the registrar: turn DNSSEC OFF and auto-renew ON.
   - Back in Netlify: HTTPS > Verify DNS configuration. The free certificate
     usually appears within an hour.

4. Things to swap in when you have them
   - Amazon link: in index.html, search for "amazon.com/s?k=" and replace it with
     your book's exact Amazon page.
   - Highlight reel: replace assets/larry-stephens-reel.mp4 (same file name).
   - A higher-resolution book cover: replace assets/stripped-bare-but-unbroken.jpg.
