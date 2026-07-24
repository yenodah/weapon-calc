# Gertrud & Telamon Weapon Cost Calculator

A simple bulk-order cost calculator for the weapons crafted by **Gertrud** (Kurzick, in Vasburg Armory) and **Telamon** (Luxon, in Leviathan Pits) in *Guild Wars*. Both weaponsmiths stock the exact same 42 weapons, so this tool covers both.

Set a quantity for each weapon you want and it totals the crafting materials and the full cost (platinum crafting fee + materials), with material prices pulled live from the Kamadan material trader.

**Live tool:** _add your GitHub Pages URL here once it's deployed_

## Features

- All 42 weapons with profession, type, attribute requirement, materials, and base fee
- Sort by any column (click a header; click again to reverse)
- Filter by item, attribute, or material
- Shopping cart totals: items ordered, materials needed, and total cost in platinum
- **Live material prices** from Kamadan Trade Chat, fetched when the page loads (with a refresh link)
- Guild Wars Wiki material icons and profession tango icons
- Light and dark mode

## How prices work

Material prices come from the [Kamadan Trade Chat](https://kamadan.gwtoolbox.com/) material-trader feed and are fetched once when you open the page. Because that feed doesn't send CORS headers, the page requests it through a public CORS proxy and falls back to a built-in price snapshot if the feed can't be reached. Common materials are quoted per 10 and rare materials per 1; the tool normalizes both to a per-unit cost.

## Editing / contributing

This is a single self-contained file — everything lives in `index.html` (HTML, CSS, and JavaScript). To change anything, edit that one file and commit. No build step, no dependencies.

## Credits

Created by **Zoe Jo** & **Yen Odah**.

Questions or feedback? Whisper `Yen Odah` in-game, or message [u/yen_odah](https://www.reddit.com/user/yen_odah) on Reddit.

## Data sources

- Weapon data: [Gertrud](https://wiki.guildwars.com/wiki/Gertrud) & [Telamon](https://wiki.guildwars.com/wiki/Telamon) on the official Guild Wars Wiki
- Material prices: [Kamadan Trade Chat](https://kamadan.gwtoolbox.com/)
- Material & profession icons: Guild Wars Wiki

## License

Code is released under the MIT License (see [LICENSE](LICENSE)). Guild Wars, its assets, icons, and data are trademarks and copyright of ArenaNet / NCSoft. This tool is a fan project and is not affiliated with or endorsed by ArenaNet or NCSoft.
