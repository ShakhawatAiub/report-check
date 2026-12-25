# Report Check

**Open the page: https://shakhawataiub.github.io/report-check/**

[বাংলায় পড়ুন](README.bn.md)

A small web page that looks for signs that a Turnitin report PDF is fake. It is for students who paid someone for a report and have no Turnitin account to check it with.

The page is in English and Bangla. Use the buttons at the top to switch, or add `?lang=bn` to the address to open it in Bangla.

## How to use it

1. Open the page.
2. Choose one or more report PDFs.
3. Read the result and the reasons for each file.

Files stay on your phone or computer. Nothing is uploaded.

## What it checks

- Whether the submission number fits the date printed on the report
- Whether the PDF was built the way real reports are
- Whether the times, sizes, page count and character count agree
- Whether two reports of the same submission give the same details

## What the results mean

| Result | Meaning |
|---|---|
| No signs found | Nothing points to a fake |
| Small mismatch | One small thing is off, which proves nothing by itself |
| Suspicious | Some things don't match, but not enough to call it fake |
| Signs of a fake | There are strong signs that the report is fake |
| Partly checked | Everything else agrees, but the number could not be matched to a date |
| No ID | The report shows no Submission ID or date |
| Not recognised | The file could not be read as a Turnitin report |

## What it can't do

- No signs found does not mean 100% real. Only Turnitin, or the person whose account was used, can be certain.
- Signs of a fake don't show who made it. Don't accuse anyone on this result alone.
- This is an experimental version. It has been tested on 85 reports: 80 believed to be real and 5 found to be fake. The fakes are of only 3 kinds, so it may miss new kinds.
- It can't yet read reports from 2022–23 properly, or reports in languages other than English and Spanish.
- In the classic report design, the number can be older than the date when a new file is sent to the same slot. That is not proof of a fake.

## Put it online with GitHub Pages

1. Upload `index.html`, both README files and the `lib` folder to the top level of a public repository.
2. Go to **Settings**, then **Pages**. Choose **Deploy from a branch**, then **main** and **/(root)**, and save.
3. After a few minutes the page is at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

To use it without the internet, download the files and open `index.html`. Keep the `lib` folder next to it.

## Updating the date list

Numbers are compared with a list of known reports, called `KNOWN`, inside `index.html`. It holds only submission numbers and submission times. When you have a report you know is real, add its number and submission time (UTC) in rising order. Update the list at least once a month, or new reports may be judged wrongly.

## Who made it

- Idea, sample files and testing: Shakhawat Hossain
- Code: written with Claude (AI)
- Code review: not done yet

This project is not affiliated with or endorsed by Turnitin. Turnitin is a trademark of its owner. PDFs are read with [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla (Apache License 2.0, see `lib/LICENSE-pdfjs.txt`).
