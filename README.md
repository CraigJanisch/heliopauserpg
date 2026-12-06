# Heliopause RPG website (heliopauserpg.com)

Static site, no build step. Its look matches the character generator
(`heliopause-chargen`): the same header art, colors, fonts and components.

- `index.html` - main page
- `thanks.html` - shown after the launch-news sign-up
- `assets/site.css` - styles, with tokens copied from `heliopause-chargen/src/styles.css`
- `assets/hero.jpg`, `assets/hero-small.jpg` - header art, copied from `heliopause-chargen/public/brand/`
- `assets/favicon.svg` - the Heliopause mark

Preview locally: `python3 -m http.server 5200`, then open http://localhost:5200

## Deploy
1. Push to CraigJanisch/heliopauserpg.
2. Netlify: Add new project > Import from GitHub > pick the repo. Build command: none. Publish directory: / (root).
3. Netlify > Forms: enable form detection so the `launch-news` sign-up form collects emails.
4. Netlify > Domain management: add heliopauserpg.com and www.heliopauserpg.com.
5. Cloudflare DNS (DNS only / gray cloud):
   - CNAME  @    -> <new-project>.netlify.app
   - CNAME  www  -> <new-project>.netlify.app
   Plus any TXT verification record Netlify asks for.
6. If the certificate fails at first, wait 10-30 minutes and click Verify DNS configuration.
