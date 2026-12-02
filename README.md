# Apocalypse RP Admin Guide

A searchable, single-page reference of every item spawn code and admin command for the **Apocalypse RP** FiveM server (QBCore framework), built for the CodderDragon scripts.

**Live site:** https://kaancanbaydar.github.io/apocalypse-rp-admin-guide/

> The guide's content is in Turkish because the server's staff are Turkish. Code and documentation are in English.

## Features

- **Item guide:** 350+ items across 35 categories (melee, pistols, rifles, ammo, food, medical, materials and more) plus 41 weapon tints, each with its spawn code and in-game name
- **Admin commands:** custom commands for the server's systems (RP media, zombies, radiation, health and disease, loot management, teleport zones) with syntax, arguments, examples and required permission level
- Instant search across item names, codes and commands
- Permission badges (public, admin, super admin) and "new" tags for recently added items
- Automatic light and dark theme
- Zero dependencies: one self-contained HTML file with inline CSS and JavaScript

## Usage

Open the live site, or download `index.html` and open it in any browser. Spawn an item in game with:

```
/giveitem [player id] [item code] [amount]
```

## Updating the guide

All data lives in plain JavaScript arrays inside `index.html`:

| Array | Contents |
|---|---|
| `DATA` | Item categories: `["Category", [["item_code", "Display name"], ...]]` |
| `TINTS` | Weapon tint list |
| `COMMANDS` | Command groups with `cmd`, `syntax`, `desc`, `perm` and `args` |

Edit the arrays, commit, and GitHub Pages republishes the site automatically. Item codes should match `qb-core/shared/items.lua` on the server.

## Hosting

The site is served by GitHub Pages from the `main` branch root. `esya-kod-rehberi.html` is kept only as a redirect so older links keep working.

## License

[MIT](LICENSE) © 2026 Kaan Can Baydar
