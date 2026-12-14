# Harvard-ish – Cite Them Right Harvard references for Claude

*Independent project, not affiliated with or endorsed by Bloomsbury Publishing, the authors of Cite Them Right, Harvard University or any other university.*

A Claude skill that drafts **Harvard references in Cite Them Right style** from a file, URL, photo, screenshot or pasted text. It follows the 13th edition (Pears and Shields, 2025) and supplies both forms of the reference.

- **Reference list entry**, ready to paste
- **In-text citation**, parenthetical and narrative

It covers about 70 source types: books, ebooks, chapters, journal, newspaper and magazine articles, reports, theses, online pages, blogs, Wikipedia, datasets, maps, software, social media (X, Instagram, TikTok, Reddit, LinkedIn …), YouTube, films, TV, podcasts, music, images and artworks, graffiti, archive material, lectures, emails, interviews, UK and EU law, sacred texts, manga, leaflets, and generative AI. It also corrects entries in the retired "ARU Harvard" style or older editions.

[Privacy](#privacy) · [Disclaimer](#disclaimer) · [License](#license)

## Getting started

**Claude directory:** once listed, add Harvard-ish from the plugin directory in Claude.

**Claude Code:** install it in one step (Claude Code 2.1.275 or later):

```
/plugin install harvard-ish --marketplace capitalpast/harvard-ish
```

On older versions, add this repository, `capitalpast/harvard-ish`, as a plugin marketplace and choose the plugin `harvard-ish` from it, as described in Claude Code's plugin documentation. The skill is then available as `/harvard-ish:cite` and is also used automatically whenever you ask Claude for a Harvard reference. Updates arrive through the marketplace.

**Local versions.** To try this checkout in Claude Code, run `claude --plugin-dir ./harvard-ish` from the directory above the repository. This loads the local plugin for that session. For Claude's custom skill upload, zip the `cite/` folder under `skills/` with `cite/SKILL.md` inside. The standalone skill also works as project instructions.

## Usage

Give Claude a source, for example:

- "Harvard reference please: DOI 10.5555/rme.2019.0254"
- a photo of a book's title page plus "page 12"
- a PDF file
- the online address of a TikTok video, or a YouTube video with a timestamp
- an old entry in "ARU Harvard" style to correct

Several sources at once give you a sorted reference list. Claude replies with the source type, the reference list entry, the in-text citation and a list of missing or uncertain details.

Example output for a journal article:

```
Source type:     Journal article with DOI
Reference list:  Halvorsen, T.R. and Brandt, L. (2019) 'Profiling coastal visitors', Review of Maritime Economics, 47(4), pp. 297–312. Available at: [full DOI]
In text:         (Halvorsen and Brandt, 2019) · narrative: Halvorsen and Brandt (2019)
```

(An invented example source. In the reference list, *Review of Maritime Economics* is italic, and the DOI is written out in full.)

Missing details are never invented: the skill inserts visible placeholders such as `[MISSING: page]` or `[CHECK: date]` and asks for them. For sources read online without a DOI, the access date defaults to today.

## What the plugin does

The plugin contains one skill (instructions for Claude) and no code, hooks or MCP servers. It sends nothing anywhere by itself. When you give it an online address, DOI or ISBN, Claude may open that page, the DOI resolver or a library catalogue with its normal web tools to complete the reference.

## Sources

1. Pears, R. and Shields, G. (2025) *Cite them right: the essential referencing guide*. 13th edn. Bloomsbury Academic.
2. Cite Them Right Online (updated to the 13th edition on 31 July 2025)
3. Anglia Ruskin University Library – Harvard referencing (Cite Them Right), ARU Harvard vs Cite Them Right, Referencing AI
4. The Open University – Quick guide to Harvard referencing (Cite Them Right)

The rulebook and the promo page live in the companion repository capitalpast/harvard-ish-site on GitHub.

## Checked against the 13th edition

The skill was tested with 111 sources against the printed 13th edition (December 2026). Version 1.1.1 adds templates for the source types that were still missing, and a short list for rarer types. A further run with 500 sources (December 2026) led to version 1.1.14: italics for event names, module codes and terminal databases, title case for titles in citations, DOIs keep their own capitals, and several smaller templates.

Version **1.1.15** incorporated a further review against the Harvard section of the 13th edition; version **1.1.16** keeps its rule fixes but restores the default access date (today), the full disclaimer and the list of medium labels. A model test with 500 new sources (December 2026) led to version **1.1.17**: clearer forms for Commons papers, Law Commission reports, EU treaties, certificates, box sets, TV series numbering, sections of Acts, anonymised names in citations and unsigned newspaper articles in the same year. It clarifies access dates, name particles, multi-volume works, UK and EU legislation, datasets and lecture formatting. The skill contains 134 detailed template rows and 33 shorter patterns. Sample coverage varies by source type.

The distinction between titles in a reference list and in the text matters for both parenthetical and narrative citations. For example, an unsigned book can begin `*Lighthouses of the north coast* (2025)` in the list and appear as `(*Lighthouses of the North Coast*, 2025)` or `*Lighthouses of the North Coast* (2025)` in the text.

| Rule | Result |
|---|---|
| Place of publication | Omit by default. Keep significant places, including for early printed works. |
| English titles in the list | `*Reading the coastline: a field guide*` and `*Reading the coastline: North Sea ports*`. A colon or dash alone does not require a capital. Preserve names, periodical title case and original-language book titles. |
| Four or more authors or editors | `Moriyama, A. *et al.*` and `(Moriyama *et al.*, 2020)`. For editors use `(eds)` in the list. |
| Multi-volume works | `*Title* (3 vols).` or `*Title*. 2nd edn. (3 vols).` |
| Sources read online | `Available at: [online address] (Accessed: 3 December 2026).` Access date defaults to today. |
| DOI | Keep the capitals of the DOI identifier and use the lower-case resolver `https://doi.org/`. Omit the final full stop and access date. Keep the date for in-press articles and pre-proofs. |
| UK Acts and EU regulations | `(*Coastal Protection Act 2022*)` and `('Regulation (EU) 2018/742', 2018)` |
| Data | Use `'Research data title'.` for credited research datasets and `*Map data title* [Dataset].` for cartographic datafiles. |
| Recorded lectures | `'*Building sea walls*' [Recorded lecture]. *CIV2310: BEng Civil Engineering*.` |
| Newspaper article with no author | the newspaper comes first: `*The Northfield Courier* (2024a) 'Title', 1 June, p. 7.` |
| Paragraph and timestamp locators | `(Brandt, 2018, para. 4)`, `(Harbour Light Museum, 2024, 07:25)` |
| Streaming services | `Available at: Netflix (Accessed: …)` instead of an online address |
| Social media | post text in quotation marks, platform in square brackets: `[X]`, `[TikTok]`, `[Instagram]` |
| Generative AI, private chat | `Anthropic (2026) Claude response to Ines Marr, 17 February.` |
| AI content from a share page: text, images, code, video | prompt and online address in the entry |
| Sacred texts | title not italic, chapter and verse as the locator |
| Manga and graphic novels | roles in brackets, `(4 vols)` |
| Graffiti, stock images, infographics | `[Graffiti]`, `[Microsoft stock image]` without an online address, `[Infographic]` |
| Leaflets and museum display boards | own templates |
| Cases, Hansard, bills, EU and UN documents | case name in quotation marks, Hansard volume and column |
| Reviews, live performances, presentation slides | `Review of *…*`, `[Venue, city. Day Month]`, `[Presentation slides]` |
| Unpublished and confidential documents | `Unpublished.`, anonymised `[Placement care home]` |

Templates marked ⚠ in the skill (for example comments on social media posts) have no example in the book and should be checked in Cite Them Right Online.

## Repository layout

- The plugin manifest (name, version, author, icon) and the marketplace catalog, in the hidden plugin folder at the repository root. This repository is also its own marketplace.
- `skills/cite/SKILL.md`: the skill (rules, templates, workflow).

## Releasing a new version

1. Change the skill.
2. Increase the version number in the plugin manifest (e.g., `1.0.0` → `1.1.0`). Without a new version number, users don't receive the update.
3. Validate the plugin and merge into `main`.

## Privacy

Harvard-ish is a skill: plain instructions for Claude, with no code, no server, no connectors, no hooks and no tracking. It processes only the sources you give Claude in your conversation (text, files, online addresses, images), and only to build the reference you ask for. Those sources can contain personal data such as author names; the plugin reads them but does not store them, and the plugin's author receives nothing. When you give an online address, DOI or ISBN, the skill tells Claude to look it up with Claude's own web tools, as it would without the plugin: the page itself, the DOI resolver and the Crossref metadata service for DOIs, and a library catalogue such as Open Library for ISBNs. Only the online address, DOI or ISBN is sent in these lookups, and only when Claude's web tools are available to you. The plugin sends nothing anywhere else. How your conversations are handled is governed by Anthropic's privacy policy for the Claude product you use.

Questions: open an issue in this repository on GitHub.

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or sponsored by Bloomsbury Publishing, the authors of Cite Them Right, Harvard University, Anglia Ruskin University or any other university. "Harvard" here names the author-date referencing style, and "Cite Them Right" is used only to describe the version of that style the plugin follows. The plugin contains no text from the book: the rules are summarised in our own words, and all example references are invented (persons, works, publishers, dates, numbers, DOIs and online addresses). For authoritative guidance, consult Cite Them Right Online or the book itself, and always check your module guide.

References generated with this plugin can contain errors. Check them against the source and any requirements of your institution.

## License

MIT.
