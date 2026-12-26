# Hypixel Daily Skip

**[Add it to Chrome](https://chromewebstore.google.com/detail/hypixel-daily-skip/aclmfccneoegionmphhfjhcfngjfakgn)** · Claims your daily reward on Hypixel without the wait. It presses **Skip** as soon as the button shows up and turns the three cards over, so you only choose one.

<table>
  <tr>
    <td width="68%"><a href="https://www.youtube.com/watch?v=THPDR4GgqZk"><img src=".github/video.webp" alt="The daily reward page of Hypixel, with three cards face down. Click to watch the video" width="100%" /></a></td>
    <td><img src=".github/popup.webp" alt="The window of the extension: a switch for the whole extension, one for each automation, and the language" width="100%" /></td>
  </tr>
</table>

[Watch it working](https://www.youtube.com/watch?v=THPDR4GgqZk) on YouTube.

Each automation has its own switch, and the extension speaks English, Portuguese, Spanish, French and German. It only runs on `https://rewards.hypixel.net/claim-reward/`, and collects nothing. The only thing it asks the internet is whether GitHub has a newer version.

## Installing it without the store

1. Download `load-unpacked.zip` from the [releases](https://github.com/LucasHenriqueDiniz/hypixel-daily-skip/releases) and extract it.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the folder.

## Changing it

```bash
npm install
npm run typecheck
npm run build            # then load this folder in chrome://extensions
npm run package:zip      # the zip for the store
```

What happens on the page is in `src/content/main.ts`, and the text of each language in `_locales/`. Every push to `main` makes a new `load-unpacked.zip`.

This extension has no connection with Hypixel.
