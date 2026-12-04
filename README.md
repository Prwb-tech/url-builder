# URL Builder: tag links with UTM parameters right in your browser

![Version](https://img.shields.io/badge/version-1.0.0-blue) ![Users](https://img.shields.io/badge/users-14-green) ![Rating](https://img.shields.io/badge/rating-not%20rated%20yet-lightgrey)

URL Builder is a Chrome extension that turns any HTTP or HTTPS address into a tagged campaign link inside a local tab. Click the toolbar icon and the page address lands in a form. You fill in source, medium and campaign, check the preview, then copy the finished link. The result is a normal address with the tags appended, readable by any analytics platform that understands UTMs. It fits marketers who tag links for newsletters or social posts and want one naming scheme across campaigns.

> [**📦 Install URL Builder from Chrome Web Store**](https://chromewebstore.google.com/detail/url-builder/gcclfldffkgcgempiamcecfkpiafkjmf
) — free, one click, no sign-up
<p align="center">
  <img src="screenshots/url-builder-form.png" alt="utm link generator form filled for a spring newsletter">
</p>

<!-- СКРИН: попап расширения на любой странице: адрес страницы захвачен в форму, поля source, medium, campaign заполнены, ниже опциональные content и term, внизу строка превью -->

## What it does

The toolbar click captures the address of the page you are on as a snapshot, so the form holds the URL even after you scroll on or switch tabs. Three fields are required and two stay optional. Query parameters that have nothing to do with tagging survive untouched, the part of the address after the hash stays in place, and punctuation in your values is encoded automatically.

Saved shortcuts pair a channel name with its source and medium values, which turns the tool into a repeatable utm builder template for every campaign. Pick a shortcut when a channel repeats and the two fields fill themselves. A draft survives between sessions until you copy the link out. Your spelling is kept as typed, so a source named Newsletter and one named newsletter stay distinguishable.

The whole extension weighs about 57 KiB. The store listing is translated into 52 languages, while the interface itself stays in English.

<p align="center">
  <img src="screenshots/utm-link-creator.png" alt="campaign link generator preview before copying a tagged link">
</p>

<!-- СКРИН: строка превью с собранной ссылкой: UTM-метки в конце адреса закодированы, рядом кнопка copy -->

## How it works

Open the page you plan to share and click the icon. The icon works on any page with an http or https address. Fill the required fields, or pick a saved shortcut if one matches the channel. The preview line shows the finished address, and the copy button puts it on the clipboard. There is nothing to sign into, and nothing leaves the window while you work.

## Features

- Captures the page address through the toolbar icon, as a snapshot
- Keeps unrelated query parameters and the URL fragment intact
- Channel shortcuts: a saved name carries the source and medium pair
- Preview of the full tagged address before copying
- Local draft that survives between sessions
- Careful handling of already-tagged addresses: keep your tags or import the existing set
- Works with HTTP and HTTPS
- Interface in English

## Who it's for

Newsletter teams can tag every send in the same scheme. Agencies hand clients links that stay comparable across months. Solo marketers running banners and social posts keep one naming ruleset instead of five ad hoc ones. Follow-up emails count too: a tagged link in a reply thread says which follow-up it came from. When several people write the links, the saved shortcuts pin the same source and medium pair for everyone.

## Who should skip it

If you expect click counts, URL Builder is the wrong tool: it adds labels and does not collect clicks or produce reports. Advertising macros are treated as plain text, so nothing expands them into real values. Tags can invalidate signed URLs, the kind that carry an access signature in the address, so test such links after tagging.

## FAQ

**Is this the campaign URL builder made by Google?**
No. It is an independent extension with no affiliation to Google. The job is the same, building tagged links, but this one runs locally in your browser tab.

**How do I create utm code for a page?**
Open the page, click the toolbar icon and fill in the fields the form marks as required. The preview shows the tagged address, and the copy button finishes the job.

**What happens if a link already has tags?**
The extension asks what to do: keep your new tags or import the existing set. It never mixes the two, and addresses with duplicate tags cannot be imported.

<p align="center">
  <img src="screenshots/create-utm-link.png" alt="add utm to url without breaking existing tags">
</p>

<!-- СКРИН: диалог на ссылке, где уже есть UTM-метки: выбор между keep your tags и import the existing set -->

## Privacy

Page access is temporary and starts only from an explicit toolbar click, which captures the address and nothing else from the page. Entries live in local extension storage and are not sent to a server; saved shortcuts and drafts stay in the same storage. The developer declares no data collection, no sale of data and no use of it for unrelated purposes. The privacy page linked below spells out each case.

## Links

- **Install** — [Chrome Web Store](https://chromewebstore.google.com/detail/url-builder/gcclfldffkgcgempiamcecfkpiafkjmf) — free, one click, no sign-up.
- **Privacy** — what URL Builder does and doesn't collect: https://pinwisp.com/url-builder/privacy/
- **More free tools** — [pinwisp.com](https://pinwisp.com) — other small, useful utilities from the same developer.

If URL Builder helped you name campaign links consistently, a short review on the store page helps the next user find it faster than any store search.
