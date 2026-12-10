# re:Invent 2026 keynotes, distilled

An interactive recap of the AWS re:Invent 2026 keynotes. It is for builders, partners and customers who want the announcements, customer stories and quotes from each keynote without watching every session end to end.

## What the page does

- Each keynote has its own tab. The CEO tab opens by default. The hash links `#developer`, `#ceo`, `#data-ai`, `#partner` and `#innovation` open a tab directly.
- The "Scrub the session" panel holds the embedded session video and a session ruler. Scrubbing the ruler seeks the video, and playback moves the ruler and highlights the update that is on stage.
- "Every update, in stage order" lists the announcements as cards, with search and category filters. A card's timestamp plays that moment in the video.
- "Customer stories" and "Lines worth repeating" list the on-stage customer evidence and quotes, each with a timestamp.
- The tool rail opens Share, Themes, Sources and Video drawers. Share draws a quote card on a local canvas and downloads it as a PNG. Nothing is uploaded.

## Intended use

This is sample code, for non-production usage. You should work with your security and legal teams to meet your organizational security, regulatory and compliance requirements before deployment.

## Run it locally

The page is one self-contained HTML file. Open `index.html` in a browser, or serve the folder on your own machine:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://127.0.0.1:8000/.

## What the page loads

- The YouTube IFrame API from `https://www.youtube.com`, for the embedded player. If the player cannot load, the timestamp links still open the video on YouTube.
- No other scripts, web fonts, analytics or cookies of its own.
- `localStorage` in the visitor's own browser, under keys that start with `keynote-`. They hold three preferences: the light or dark theme, the last playback position per keynote, and an optional YouTube link per keynote that the visitor enters in the Video drawer. The page accepts only YouTube links, and the timestamp links then open that video on youtube.com. Nothing leaves the browser.

All links point to public sources, such as aws.amazon.com, aboutamazon.com and the session videos on YouTube.

## Sources and accuracy

The content is built from the session videos and checked against AWS launch material published during re:Invent 2026. It is an unofficial recap, not an AWS publication. Wording can differ from the captions. Performance, price and customer figures are as reported on stage or in AWS launch posts, and availability can change after the event.

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This project is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file.
