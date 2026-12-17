# Phishing Spotter

A ten-question phishing-awareness quiz that runs in the browser. The visitor reads a realistic email or text message, decides **phishing** or **legitimate**, and immediately sees the exact tell that gave it away: the lookalike domain, the urgency, the mismatched link, the executable attachment, the request for a password.

**Live demo:** https://khaledattallah.github.io/phishing-quiz/

![Phishing Spotter quiz](screenshot.png)

## Why this exists

Most security-awareness training is a slideshow with a quiz at the end, and people click through it without reading. This is the opposite: ten messages, ten decisions, one sentence of explanation each. It takes about four minutes, it works on a phone, and it teaches one habit that actually stops attacks, which is reading the domain instead of the logo.

It is also the thing I use to explain what I do: security is mostly small, repeatable checks, not drama.

## What it demonstrates

- **Security knowledge applied, not quoted.** The ten items cover the patterns that reach real inboxes: display-name spoofing, lookalike and homoglyph domains (`micros0ft` with a zero), double file extensions (`.xlsx.exe`), payroll and bank-detail fraud, courier smishing, fake recruiters, and password-expiry pages that ask you to confirm your current password.
- **Four legitimate messages mixed in.** A quiz where every item is a phishing attempt teaches nothing, because the visitor learns to click one button. Every legitimate message is there to show what a trustworthy one looks like, and why.
- **Plain-English explanations.** Each answer names the specific tell and says what to do instead, in language a non-technical colleague can act on.
- **Front-end work with no dependencies.** One `index.html`, no build step, no framework, no CDN, no fonts to load, no analytics, no cookies. It works offline from a file, and it stays working years from now because there is nothing to break.
- **Responsive and accessible.** Mobile-first layout, checked down to a 320px screen; real buttons with focus states, so it can be completed with a keyboard; the feedback panel is announced to screen readers.

## Run it

Download the folder and open `index.html` in any browser. That is the whole setup.

## Publish it on GitHub Pages

1. Create a public repository called `phishing-quiz`, then upload `index.html`, `README.md`, `screenshot.png` and `screenshot-phone.png`.
2. In the repository, go to **Settings → Pages**. Under **Source**, choose **Deploy from a branch**, set the branch to `main` and the folder to `/ (root)`, then **Save**.
3. Wait about a minute and reload the Pages settings page. Your link appears at the top: `https://<your-username>.github.io/phishing-quiz/`.

The same page works as a subfolder of a personal site, and the file also opens straight from a phone if you send it to yourself.

## Editing the messages

Everything is in one array near the top of the script in `index.html`:

```js
{
  id: 1,
  channel: "Email",                     // or "SMS"
  from: "IT Service Desk",
  addr: "it-helpdesk@amity-dubai-support.com",
  subject: "Action required: your mailbox is 98% full",
  body: ["Dear User,", "..."],          // one string per paragraph
  link: { label: "Re-validate my mailbox", url: "http://..." },
  verdict: "phishing",                  // or "legit"
  tells: ["Display name is not the address", "..."],
  explanation: "Why it works, and what to do instead."
}
```

Add an item, then add its `id` to the `ORDER` array below, which sets the order the visitor sees. Keep a mix of phishing and legitimate items, and keep the domains fictional: a real company's name on a fake address is a legal problem, and a dead domain makes the demo useless.

The footer line at the bottom of the page is the one to edit with your own contact details.

## Use it for your team

I build versions of this with a company's own email templates, its real suppliers, and the attacks its staff actually receive, then hand over the results by department so the training can be targeted. If you want that, get in touch: `[your email]` <!-- TODO: put your contact email here and in the page footer -->.

## Notes

- No data leaves the browser: there is no backend, no storage and no tracking. Scores reset on reload.
- The messages are fictional. The domains in them do not exist and are not meant to.
- Free to reuse and adapt with attribution.
