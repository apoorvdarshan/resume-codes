# resume.codes

[Open the free resume builder](https://resume-codes.apoorvdarshan.com) to write a resume in your browser, see changes as you type, and download a PDF or PNG. No signup required.

## Try it with a sample

1. Select **Load Sample** before entering your own details. It replaces the current form contents.
2. Change **Full Name** to `Alex Chen` and watch the preview heading update.
3. Edit a project bullet or add a certification, then choose an export. The preview watermark stays out of both downloads.

| Button | Example download | Format |
| --- | --- | --- |
| **Export PDF** | `Alex Chen.pdf` | US Letter, portrait |
| **Export Image** | `Alex Chen.png` | PNG with a white background |

**Before closing the tab:** Export a copy and keep your original text. The builder saves draft data in browser storage, but reloading the page doesn't automatically restore the full form.

## Run locally

With Python 3 installed, run this from the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ in your browser. The site uses static HTML, CSS, and JavaScript, so there's no build step.

## Template credit

The [LaTeX resume template](resume.tex) is by Jake Gutierrez, based on [sb2nov/resume](https://github.com/sb2nov/resume), and carries the MIT license.
