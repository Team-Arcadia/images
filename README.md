# Team Arcadia images

Public hosting for the pictures shown on Team Arcadia project pages (CurseForge, Modrinth, websites).
The source repositories can stay private: pages load their pictures from here through GitHub Pages
(jsDelivr refuses a repository over 50 MB, which this one is).

## Layout

```
mods/<mod-id>/curseforge/      everything a CurseForge page loads (banners, titles, badges, divider)
mods/<mod-id>/curseforge/icons/        feature icons
mods/<mod-id>/curseforge/screenshots/  gallery pictures (uploaded to CurseForge by hand)
shared/<project>/              pictures used by several pages (the Arcadia V2 server banner)
```

Address of a file: `https://team-arcadia.github.io/images/<path>`

Pages older than this move were published with `https://cdn.jsdelivr.net/gh/Team-Arcadia/images@main/<path>`;
those addresses keep only what jsDelivr already cached. Rebuild such a page to move it to Pages.

| Project | Folder |
|---|---|
| Are You Sure? | `mods/areyousure/curseforge/` |
| Arcadia Admin Panel | `mods/arcadiaadminpanel/curseforge/` |
| Arcadia Auction House | `mods/arcadia_ah/curseforge/` |
| Arcadia Games | `mods/arcadia-games/curseforge/` |
| Arcadia Lib | `mods/arcadia_lib/curseforge/` |
| Arcadia LootBox | `mods/arcadialootbox/curseforge/` |
| Arcadia Pets | `mods/arcadia_pets/curseforge/` |
| Arcadia Prestige | `mods/arcadia_prestige/curseforge/` |
| Arcadia SkyBlock | `mods/arcadia_skyblock/curseforge/` |
| Arcadia Skyblock (modpack) | `mods/arcadia-skyblock-pack/curseforge/` |
| Arcadia Spawn | `mods/arcadia_spawn/curseforge/` |
| Arcadia V2: Echoes of Power (modpack) | `mods/arcadia-v2/curseforge/` |
| My Girlfriend Laura | `mods/lauramod/curseforge/` |
| Just Replay | `mods/justreplay/curseforge/` |
| RS Polymorph | `mods/rspolymorph/curseforge/` |

## Rules

- Files are generated in each mod's repository (`images/`, by `images/tools/`) and copied here; never edit them by hand.
- Every file stays under 2 MB.
- After replacing a file, GitHub Pages serves the new one within a few minutes (its cache lasts 10 minutes).
- `.nojekyll` at the root makes Pages serve every file as it is: never remove it.

Author: vyrriox

---

# Images Team Arcadia (Version Française)

Hébergement public des images des pages de projets Team Arcadia (CurseForge, Modrinth, sites).
Les dépôts sources peuvent rester privés : les pages chargent leurs images d'ici via GitHub Pages
(jsDelivr refuse un dépôt de plus de 50 Mo, ce qui est le cas de celui-ci).

## Organisation

```
mods/<id-du-mod>/curseforge/              tout ce que charge une page CurseForge (bannières, titres, badges, séparateur)
mods/<id-du-mod>/curseforge/icons/        icônes des fonctionnalités
mods/<id-du-mod>/curseforge/screenshots/  images de galerie (envoyées à la main sur CurseForge)
shared/<projet>/                          images utilisées par plusieurs pages (bannière du serveur Arcadia V2)
```

Adresse d'un fichier : `https://team-arcadia.github.io/images/<chemin>`

Les pages publiées avant ce changement utilisent `https://cdn.jsdelivr.net/gh/Team-Arcadia/images@main/<chemin>` ;
ces adresses ne servent plus que ce que jsDelivr a déjà en cache. Reconstruire une telle page la passe sur Pages.

| Projet | Dossier |
|---|---|
| Are You Sure? | `mods/areyousure/curseforge/` |
| Arcadia Admin Panel | `mods/arcadiaadminpanel/curseforge/` |
| Arcadia Auction House | `mods/arcadia_ah/curseforge/` |
| Arcadia Games | `mods/arcadia-games/curseforge/` |
| Arcadia Lib | `mods/arcadia_lib/curseforge/` |
| Arcadia LootBox | `mods/arcadialootbox/curseforge/` |
| Arcadia Pets | `mods/arcadia_pets/curseforge/` |
| Arcadia Prestige | `mods/arcadia_prestige/curseforge/` |
| Arcadia SkyBlock | `mods/arcadia_skyblock/curseforge/` |
| Arcadia Skyblock (modpack) | `mods/arcadia-skyblock-pack/curseforge/` |
| Arcadia Spawn | `mods/arcadia_spawn/curseforge/` |
| Arcadia V2: Echoes of Power (modpack) | `mods/arcadia-v2/curseforge/` |
| My Girlfriend Laura | `mods/lauramod/curseforge/` |
| Just Replay | `mods/justreplay/curseforge/` |
| RS Polymorph | `mods/rspolymorph/curseforge/` |

## Règles

- Les fichiers sont générés dans le dépôt de chaque mod (`images/`, par `images/tools/`) puis copiés ici ; jamais modifiés à la main.
- Chaque fichier fait moins de 2 Mo.
- Après remplacement d'un fichier, GitHub Pages sert le nouveau en quelques minutes (cache de 10 minutes).
- `.nojekyll` à la racine fait servir chaque fichier tel quel par Pages : ne jamais le retirer.

Auteur : vyrriox
