# SirklaPage

Nettsiden for Sirkla-appen: forside, personvernerklæring og kundestøtte, på norsk og engelsk (USA).

Statiske HTML-filer uten byggesteg, laget for GitHub Pages.

| Fil | Side |
|---|---|
| `index.html` | Forside |
| `personvern.html` | Personvernerklæring (lenke til App Store Connect) |
| `stotte.html` | Kundestøtte (lenke til App Store Connect) |
| `en.html` | Forside på engelsk |
| `privacy.html` | Personvernerklæring på engelsk (lenke til App Store Connect, English (U.S.)) |
| `support.html` | Kundestøtte på engelsk (lenke til App Store Connect, English (U.S.)) |

Hver side har en lenke til samme side på det andre språket («English» / «Norsk»), øverst og nederst.

## App Store

Sirkla er lansert, og sidene kan dukke opp i søk. Begge forsidene lenker til appen:

- Norsk: https://apps.apple.com/no/app/sirkla-period-tracker/id6846169553?l=nb
- Engelsk: https://apps.apple.com/app/sirkla-period-tracker/id6846169553 (Apple viser butikken i brukerens eget land)

Omtal bare funksjoner som er ute i App Store. Endres det hvordan data behandles, oppdater `personvern.html` og `privacy.html` og datoen øverst på begge før versjonen lanseres.

## Søk

- Alle sidene har `canonical` og `hreflang` som kobler norsk og engelsk. Forsidene har også appinformasjon (JSON-LD).
- `sitemap.xml` lister alle sidene og sendes inn i Google Search Console. Legg til nye sider der.
- Google leser ikke `robots.txt` i en undermappe, så filen her har ingen virkning. Bruk `noindex` på en side som ikke skal vises i søk.
