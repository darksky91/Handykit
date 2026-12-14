# HandyKit

Free, private online tools for everyday tasks. No login, no uploads, no paid APIs.

The whole site hangs on a clothesline like a sheet that ripples in the wind. Tap it once and it holds still.

**Live site:** https://YOUR-USERNAME.github.io/handykit/

## Tools

| Category | Tools |
| --- | --- |
| Images | Compress image, Resize image |
| PDF | Merge, Split, Rotate, Images to PDF |
| Student | Percentage, SGPA, Attendance, Age and date difference |
| Creator | Word counter, Case converter, QR code maker, Colour palette |
| Developer | JSON formatter, Base64 and URL encoder, Password generator, Hash generator, Timestamp converter, UUID generator |

## Features

- Dark purple theme that works on phones and desktops
- Files are processed in your browser and never uploaded
- One HTML file, with no build step and no server
- Uses the HTML-in-Canvas API where the browser supports it, with a canvas fallback elsewhere

## Run it locally

Download `index.html` and open it in a browser.

## Deploy on GitHub Pages

1. Upload `index.html` and `README.md` to a public repository.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then **Save**.

## Built with

HTML, CSS, JavaScript and WebGL. [pdf-lib](https://pdf-lib.js.org/) and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) load from cdnjs when first needed, and fonts come from Google Fonts. An internet connection is needed for those.
