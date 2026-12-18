# Heritage Pack translations

This is where translations of the Heritage Pack's RimWorld mods are gathered. Every listing in the pack, and the
collection itself, is meant to be easy to translate: every word a player sees sits in a translation file, and no
translator needs to read or touch code.

You don't need to know git to help. Partial translations are welcome: any line left out simply shows in English.

## How it works

A RimWorld translation is a set of XML files in a language folder:

- **Keyed** holds the interface text: buttons, messages, letters, tooltips. Each line is a key and its text.
- **DefInjected** holds the names and descriptions of things: buildings, items, research and so on.
- **Strings** holds word lists, such as the parts that generated names are built from.

## Layout

One folder per listing, then one folder per language, named exactly as the game names it in its own `Languages`
folder:

```
<Listing>/<Language>/Keyed/...
<Listing>/<Language>/DefInjected/...
<Listing>/<Language>/Strings/...
```

For example, `Mainspring/German (Deutsch)/Keyed/Mainspring.xml`.

Each listing's folder appears here when that listing opens to translation. With it comes a **translator kit**:
ready-to-fill files with the English beside every line, a note on where each line shows and what each `{PLACEHOLDER}`
holds, and a glossary of the pack's names, each marked "translate" or "keep."

Each release adds a **change list**: the lines added, changed, removed or renamed since the last one, so you only
update what moved.

## Sending a translation

Pick whichever is easiest:

1. **A pull request** to this repository, in the layout above.
2. **An issue** using the "Translation" form, with your files attached as a .zip.
3. **The discussion thread** on the listing's Steam Workshop page, with a link to your files.

Translations ship **inside each listing**, so players don't need to install anything extra. Separate translation mods
on the Workshop keep working too, and need nothing from us.

## Credit

Every translator is credited on the listing's Workshop page, in [TRANSLATORS.md](TRANSLATORS.md), and on the in-game
about page. Tell us the name you'd like to be credited under.

By sending a translation, you agree that it may ship in the Heritage Pack's listings and be updated by later
translators, with your credit kept.

## Keeping current

From version 0.3 on, keys don't change silently. A key keeps its name unless a release's change list says it was
renamed, and a line whose English meaning changes gets a new key. A language that falls far behind is labeled outdated,
never dropped.
