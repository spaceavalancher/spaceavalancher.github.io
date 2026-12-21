# GAIA 2027 maintenance

The page is `_pages/gaia2027.html`; its configurable details are in
`_data/gaia2027.yml`. Images are stored under `assets/img/gaia2027/`.

## Publishing the programme

1. Place the validated single PDF at `assets/gaia2027/GAIA2027-Booklet.pdf`.
2. Set `programme.published` to `true` in `_data/gaia2027.yml`. Optionally set
   `programme.revision` to a human-readable date.
3. Rebuild the site and check both PDF links. The button is only shown when
   publication is enabled **and** the file exists. Replace the PDF at the same
   path to publish later validated revisions; update the revision date as needed.

The PDF is the authoritative detailed programme. Update the high-level
overview in `_pages/gaia2027.html` only when appropriate.

## Practical information and archive

Update the shuttle description, registration and travel information in
`_data/gaia2027.yml` as details are confirmed. After the event, set `status` to
`archive` there and review the practical information and programme text for
historical accuracy. Archive mode hides time-sensitive registration and shuttle
details and changes the event wording. The page and locally hosted PDF remain
available at their existing URLs.

GdR IASIS is shown by name; add a logo only if a verified official asset is
available. The Les Houches logo was extracted from the official event
page's support image; the other logos and banner were obtained from the event
page or the institution's own website.
