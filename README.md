# Melbourne Community Gamelan

**Play together. Learn together.**

A mobile-first digital home for the Melbourne Community Gamelan, bringing together rehearsal organisation, musical resources and the study of Central Javanese gamelan traditions.

[**Explore the community preview →**](https://davidfernee.github.io/MelbourneCommunityGamelan/)

> **Project status:** Unofficial community preview (v0.3). This is a prototype for discussion and feedback, not an official ensemble scheduling system. Example rehearsals are fictional.

## Features

| Area | Available in the preview |
| --- | --- |
| Rehearsals | Create demonstration rehearsals, filter by instrumentalists, gérong or combined ensemble, and record local attendance responses. |
| Calendar | Export individual rehearsals as iCalendar (`.ics`) files for compatible calendar applications. |
| Music library | Add, search and access locally stored scores, lyrics, images and audio recordings, up to 25 MB per file. |
| Instrument atlas | Explore schematic illustrations and descriptions of gamelan instruments. |
| Knowledge centre | Learn about sléndro, pélog, kepatihan notation, pathet, irama, balungan and vocal traditions. |
| Heritage | An introduction to gamelan traditions, with space for the ensemble's verified history and archival material. |
| Feedback | Write suggestions and share through the device sharing sheet or clipboard. |

The interface uses a forest-green, antique-gold and ivory palette, with responsive layouts for phones, tablets and desktop browsers. On supported browsers, the preview can be installed to the home screen and reopened offline after its first successful load.

## Getting started

Open the [browser preview](https://davidfernee.github.io/MelbourneCommunityGamelan/) on your preferred device. No account or app-store download is required.

Try adding a sample rehearsal, exporting it to your calendar, browsing the instrument atlas or adding a music resource that you have permission to use. Share feedback with the project maintainer or ensemble discussion group.

### Important limitations

- Rehearsals and RSVPs are stored in browser local storage; music resources use IndexedDB. Data is specific to the browser and device and is not synchronised.
- Clearing browser data can remove locally stored information. Do not use this preview as the sole copy of important material.
- Calendar export is a one-off event file, not a live subscription. Demo events should not be mistaken for real rehearsals.
- There is no shared database, authentication, central file storage or server-side feedback submission yet.
- Instrument illustrations are schematic, not photographs of the Melbourne ensemble's instruments. Educational material requires practitioner review.
- The offline shell includes the page, icon and manifest; user-created data and music files are not included in the cache. Browser/device compatibility, accessibility and deployment testing remain outstanding.

## Development

The current preview is a lightweight static application built with HTML, CSS and vanilla JavaScript. There is no build step or package installation required.

```sh
git clone https://github.com/DavidFernee/MelbourneCommunityGamelan.git
cd MelbourneCommunityGamelan
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser. Serve through HTTP rather than opening a local file directly for more consistent browser storage behaviour.

The intended public hosting configuration is GitHub Pages, deploying the root of the `main` branch. The entry point is `index.html`. The repository includes a web app manifest and a service worker for the static app shell. Service workers require HTTPS (GitHub Pages provides this) or localhost. Offline use begins after the first successful visit; browser storage can still be cleared by the device or browser.

## Roadmap

- [x] Mobile-first browser preview and visual identity
- [x] Local rehearsal scheduling and participant filtering
- [x] Individual calendar export and local attendance responses
- [x] Local music library and introductory learning resources
- [ ] Community review of design, terminology and educational content
- [ ] Photographs and recordings of the ensemble's own instruments, with permission
- [ ] Shared database, invitation-based membership and role-based permissions
- [ ] Shared rehearsal calendar, subscriptions and notifications
- [ ] Repertoire catalogue with notation, lyrics, recordings and attribution
- [ ] Verified ensemble history and oral-history archive
- [x] Installable progressive web app shell and offline page access
- [ ] Accessibility, security and device compatibility testing

## Suggested community trial

1. Open the preview on a phone and a desktop browser.
2. Explore the rehearsal filters, calendar export, music library and learning pages.
3. Try the install prompt where the browser offers it. On iPhone or iPad, open the page in Safari and choose **Share → Add to Home Screen**.
4. Use **Share feedback…** to send a note through the phone's sharing menu, or copy it into the WhatsApp group.
5. Remember that a rehearsal or response added on one device will not appear on another.

The current share controls open the device's own sharing sheet or copy a link. They do not submit information to a project server.

## Cultural stewardship

Gamelan is a living musical tradition, not a uniform set of instruments or a single tuning standard. The project's educational focus is Central Javanese practice, with recognition of regional and individual variation. Where possible, future learning materials should be developed with the ensemble's practitioners and teachers, and reflect the tuning and character of its own instruments.

## Privacy and rights

Do not commit private membership details, real rehearsal information intended for members only, credentials, unpublished recordings or copyrighted scores to this public repository. Only upload or distribute material with appropriate permission. A public repository does not automatically grant a licence to its contents.

No application-code licence has yet been adopted. Musical, photographic and archival materials may have separate rights and permissions.

## Contributing

Suggestions from players, singers, teachers and community members are welcome. Please use [GitHub Issues](https://github.com/DavidFernee/MelbourneCommunityGamelan/issues) for non-sensitive bug reports and feature requests, or share feedback privately with the project maintainer. Contributions involving cultural or historical content should include sources and attribution.

---

Developed as a community-oriented initiative in Melbourne, Australia. The project is intended to support the ensemble and its musical heritage; official adoption and governance remain subject to community agreement.

