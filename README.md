# 🚀 Coming soon page with countdown

> **Coming Soon Launch Page with Countdown – Free HTML Template**. A bold coming soon page with a live countdown to your launch date and an email signup form.

A bright launch page for a new product, shop, event or website. A big countdown runs to your launch date, then switches to a "we are live" message by itself. Visitors can leave their email to hear when you open.

**Live demo:** https://ziadelhabashy.github.io/coming-soon-template/

![Preview](preview.png)

## Use it in 3 steps

1. **Get your own copy.** Click the green **Use this template** button at the top of this page, then **Create a new repository**. (Or click **Code → Download ZIP**.)
2. **Make it yours.** In your copy, open `index.html`, click the ✏️ pencil, change the text in the **EDIT THIS** block, and click **Commit changes**.
3. **Put it online.** Go to **Settings → Pages**, set *Branch* to `main` and folder `/ (root)`, and click **Save**. After a minute your page is at
   `https://YOUR-USERNAME.github.io/REPO-NAME/` and you can send that link.

## What to change

Open `index.html` and find the **EDIT THIS** block near the bottom:

```js
const CONFIG = {
  BRAND: 'Your Brand',
  BADGE: 'Launching soon',
  HEADLINE: '...',
  LEAD: '...',
  LAUNCH: '2027-03-01T10:00:00+02:00',   // your launch date and time
  LAUNCHED_TEXT: 'We are live! ...',
  BUTTON: 'Notify me',
  THANKS: '...',
  FORM_ENDPOINT: '',                     // your Formspree link, see below
  SOCIAL: [ { label: 'Instagram', url: '...' }, ... ],
  COPYRIGHT: '© 2027 Your Brand'
};
```

- **Collecting emails:** make a free form at [formspree.io](https://formspree.io), copy its link (like `https://formspree.io/f/abcdwxyz`) into `FORM_ENDPOINT`, and every signup is emailed to you. Without it, the form only shows a thank-you message and saves nothing.
- Add a time zone to `LAUNCH` (like `+02:00`) so everyone sees the same countdown, wherever they are.

## Good to know

- It's one file (`index.html`). No install, no build step. Open it in any browser to try it.
- Works on phones and computers.
- Fonts load from Google Fonts, so it needs internet.
- You can also host it on Vercel or Netlify by dragging the folder in.

## License

MIT. Free to use, change and share, for anyone.

## More free templates

- [Restaurant Menu with QR Code](https://github.com/ziadelhabashy/restaurant-menu-template) · [live demo](https://ziadelhabashy.github.io/restaurant-menu-template/)
- [Printable Resume Page](https://github.com/ziadelhabashy/resume-template) · [live demo](https://ziadelhabashy.github.io/resume-template/)
- [Link in Bio Page](https://github.com/ziadelhabashy/link-in-bio-template) · [live demo](https://ziadelhabashy.github.io/link-in-bio-template/)

## Keywords

coming soon page, launch page template, countdown landing page, email signup page, under construction page, pre-launch page, free html template
