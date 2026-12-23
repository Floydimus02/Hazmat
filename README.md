<p align="center"><img width="256" alt="Hazmat goggles" src="https://user-images.githubusercontent.com/14220138/117668177-36a5a180-b195-11eb-970d-2ade16c8ef48.png"></p>

<p align="left">
  <a href="https://github.com/Floydimus02/Hazmat#get-started"><img src="https://img.shields.io/badge/Install-Load%20unpacked%20%E2%86%92-7FD8BE?style=flat" alt="Install: load unpacked"></a>
  <a href="https://github.com/Floydimus02/Hazmat/stargazers"><img src="https://img.shields.io/github/stars/Floydimus02/Hazmat?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/Floydimus02/Hazmat/forks"><img src="https://img.shields.io/github/forks/Floydimus02/Hazmat?style=social" alt="GitHub forks"></a>
</p>

<p align="left">
  <a href="https://github.com/Floydimus02/Hazmat/blob/main/manifest.json"><img src="https://img.shields.io/github/manifest-json/v/Floydimus02/Hazmat?label=Version&color=7FD8BE" alt="Version"></a>
  <a href="https://github.com/Floydimus02/Hazmat/commits/main"><img src="https://img.shields.io/github/last-commit/Floydimus02/Hazmat?label=Updated&color=7FD8BE" alt="Last updated"></a>
  <a href="https://github.com/Floydimus02/Hazmat#get-started"><img src="https://img.shields.io/badge/Browser-Chrome%20%7C%20Firefox-A0C4FF" alt="Browser: Chrome and Firefox"></a>
  <a href="https://github.com/Floydimus02/Hazmat#i-stay-yours"><img src="https://img.shields.io/badge/Private-No%20server%2C%20no%20tracker-CAFFBF" alt="Private: no server, no tracker"></a>
  <a href="https://www.gnu.org/licenses/agpl-3.0.html"><img src="https://img.shields.io/badge/Licence-AGPL--3.0-FDFFB6" alt="Licence: AGPL-3.0"></a>
  <a href="https://github.com/Floydimus02/Hazmat"><img src="https://img.shields.io/badge/Free-Open%20source-FFADAD" alt="Free and open source"></a>
</p>

<p align="left">It hides the subreddits you never want to see again.</p>

## We think what we consume

`We are what we eat.`

Online, the phrase has a sequel: `We think based on what we consume.`

A tap brings an endless feed. Not all of it is accurate. Not all of it is useful. Not all of it is good for you.

Reddit holds some of the best of the internet, and some of the worst. On a bad day, [r/Popular](https://www.reddit.com/r/popular) can pull you down a spiral you never chose.

Choose what you read, and you choose a large part of your mood.

## I'm Hazmat.

I sit in your browser and watch your Reddit feed. Name a subreddit once and I remove its posts before you see them. Every time. On every page.

You keep the good vibes. I take out the rest.

<p align="left">
  <img src="https://user-images.githubusercontent.com/14220138/117666908-dd893e00-b193-11eb-922d-a3073c17a8f3.gif" alt="Hazmat hiding banned subreddits from the Reddit feed">
</p>

## Everything I do

| Element | What you get |
|---|---|
| Ban list | Add any subreddit by name, with or without `r/`. Remove it with one click |
| Feed filter | Posts from a banned subreddit disappear from your feed, including posts that load as you scroll |
| Sync | Your list syncs through your Google or Firefox account across your devices |
| Popup | Add or remove a subreddit from the toolbar without leaving the page |
| Options page | The full list, plus import and export |
| Import | Load a `.txt` file, one subreddit per line. It replaces your current list after you confirm |
| Export | Save your list as a dated `.txt` file |
| Theme | Light or dark, following your system setting |

<p align="left">
  <img width="688" alt="Hazmat options page, light theme" src="https://user-images.githubusercontent.com/14220138/117667223-36f16d00-b194-11eb-922d-a3073c17a8f3.png">
</p>

<p align="left">
  <img width="688" alt="Hazmat options page, dark theme" src="https://user-images.githubusercontent.com/14220138/117667251-3ce74e00-b194-11eb-9993-434fe9c99a78.png">
</p>

## I stay yours

- **One permission.** I ask only for `storage`, to keep your list.
- **Reddit only.** My page script runs on `reddit.com` and nowhere else.
- **No server, no tracker.** Your list lives in your browser's own sync storage. Nothing is sent to me or anyone else.
- **Readable in an afternoon.** Plain JavaScript, no build step, no frameworks.

## Get started

**Google Chrome and Chromium-based browsers** (Chrome 68 and later)

1. ⬇️ Click **Code → Download ZIP**.

   ![Download the ZIP](https://user-images.githubusercontent.com/14220138/117636725-a2294800-b170-11eb-808b-dbbe280b09ae.gif)

2. 📦 Unpack the ZIP archive.
3. 🧩 Open `chrome://extensions`.
4. 🧑‍💻 Turn on **Developer mode** (top right).

   ![Turn on developer mode](https://user-images.githubusercontent.com/14220138/117636869-c422ca80-b170-11eb-96a0-db2a85b0e591.gif)

5. 👆 Click **Load unpacked** (top left).

   ![Load unpacked](https://user-images.githubusercontent.com/14220138/117636910-cd139c00-b170-11eb-9bc6-4a48621b9076.gif)

6. 🔍 Choose the folder you unpacked.
7. 🥰 Done. Hazmat appears among your extensions. Manage your banned subreddits from its options.

**Firefox**

1. Download or clone this repository.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and choose `manifest.json`.

Firefox removes a temporary add-on when it restarts.

**What's inside**

```
Hazmat/
├── manifest.json            Extension definition (Manifest V2, Chrome and Firefox)
├── package.json             Package details and the review build script
├── src/
│   ├── app.js               Finds posts from banned subreddits in the feed and removes them
│   ├── awsm.css             Base stylesheet
│   ├── assets/              Toolbar and extension icons
│   └── options/
│       ├── popup.html       The toolbar popup
│       ├── options.html     The full options page, with import and export
│       ├── options.js       Adds, removes, imports and exports the list
│       ├── style.css        Options and popup styles
│       └── *.woff2          IBM Plex Sans
├── LICENSES/                Licences of the third-party parts, and the earlier licence
├── NOTICE.md                Who made it, how to credit it and what is covered
└── LICENSE
```

## Day to day

| To | Do |
|---|---|
| Ban a subreddit | Click the Hazmat icon, type its name and press **Add** |
| Unban a subreddit | Click **Delete** beside it |
| Back up your list | Options, **↓ Export** |
| Restore or share a list | Options, **↑ Import**, then choose a `.txt` file |
| Use it on another device | Sign in to the same Google or Firefox account. Your list follows |

## As seen on

- [Reddit: My friend and I built this extension to filter sub from r/Popular](https://www.reddit.com/r/FirefoxAddons/comments/ncvy6q/my_friend_and_i_built_this_extension_to_filter/)

P.S. To see how digital consumption shapes us, watch [The Social Dilemma](https://www.netflix.com/in/title/81254224).

## Credits

### People

| Who | What they did | Licence of their work |
|---|---|---|
| [Miloslav Voloskov (textpain)](https://github.com/textpain/) | Core programming | [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) |
| [Floydimus](https://www.prismo.net/) | Original idea, this page and maintenance | [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) |

### Built with

| What | Made by | Licence |
|---|---|---|
| [Ski goggles icon](https://icons8.com/icons/set/ski-goggles) | [Icons8](https://icons8.com) | [Icons8 licence](https://icons8.com/license), free with a link |
| [IBM Plex Sans](https://github.com/IBM/plex) | IBM | [SIL Open Font License 1.1](https://openfontlicense.org) |
| [awsm.css](https://igoradamenko.github.io/awsm.css/) | Igor Adamenko, changed by Miloslav Voloskov | [MIT](https://opensource.org/license/mit) |

## Licence

[![Licence: AGPL-3.0](https://img.shields.io/badge/Licence-AGPL--3.0-9BF6FF)](https://www.gnu.org/licenses/agpl-3.0.html)

Copyright (C) 2021 to 2026 [Miloslav Voloskov (textpain)](https://github.com/textpain/) and [Floydimus](https://www.prismo.net/).

**You can** use, study, change, share and sell Hazmat.

**You must**, if you share it or host a modified version for others:

- offer the full source under the same licence
- keep the credit to Miloslav Voloskov (textpain) and Floydimus in the code and the app
- say what you changed

**Third-party parts** keep their own licences, listed under [Credits](#credits).

**Contributions** are welcome, and are accepted under the same licence.

**No warranty.** See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for the full terms.
