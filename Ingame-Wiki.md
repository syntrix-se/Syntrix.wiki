# In-game wiki (1.2)

Since 1.2 the in-game wiki is part of Syntrix. Players open it with **F11** or the chat command `/syxwiki` (`/syxwiki <page>` opens a page, `/syxwiki reload` builds it again). It has a page tree with search, back and forward, a path line, a language switch (German and English), marks for "new" and "important" pages and an error page for authors.

## Add pages without code

Every loaded mod can put a file `Data/Syntrix-Wiki.xml` into its folder; Syntrix reads it from all mods and merges the pages. The root element is `<SyxWiki>`; pages are `<Page Id Parent Order ...>` with titles and texts in both languages. New attributes for generating mods: `Icons`, `Source`, `ExtraDe`, `ExtraEn`, and the elements `<Profile>` and `<Error>`.

## Generated pages and tables

Syntrix builds pages from the game definitions for Vanilla and every mod: ore, component, system and planet pages; tables `Ores`, `Components`, `Planets`, `OresPerPlanet`, `PlanetData`, `Recipes`; lists `Ores`, `Components`, `OresPerPlanet`, `Ingredients`, `Meals`, `Spoiled`, `Seeds`. Public planets that no `<System>` names go to the page "planets". Icons come from the definition ids.

- Generated lists show public definitions only. `<Hide Id="Type/Subtype" />` and `<Show Id="Type/Subtype" />` in a wiki file change that.
- A hand-written page with the id of a generated one stays and gets the generated blocks appended.

## Code endpoints

| Dock file method | What it does |
|---|---|
| `WikiOpen(page)`, `WikiClose()`, `WikiIsOpen()`, `WikiOnClosed(handler)` | open (null = last page), close, ask, react to closing |
| `WikiAddSource(source)` | generated pages: Syntrix calls your function with the context XML (all `<System>` lists and a page stub per page) and merges the `<SyxWiki>` text you return |
| `WikiAddTables(tables)` | fill `Auto="..."` tables and lists: (kind `Table` or `List`, auto name, system id, planet id, page id) returns a `<SyxWiki>` with one `<Table>` or `<List>`, or null if the name is not yours |
| `WikiContext()`, `WikiReload()` | context XML; build the wiki again at the next opening |
| `WikiPlanet(definition, german)`, `WikiTitle(page, german)` | planet data and page titles for your own pages |
| `WikiText(file, key, german)` | a text key of `Data/Localization/<file>.resx` (English) or `.de.resx` (German) of every loaded mod, independent of the game language |

All of them are for players; on a dedicated server they do nothing. The in-game wiki is available since API 3 (Syntrix 1.2).
