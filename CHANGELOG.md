# Changelog

Changes to the OSINT Dashboard Builder, newest first.

## 1.3 — 4 December 2026

- **Export for Substack** (File menu). Substack runs no embedded pages, so each panel goes into a post as a picture: drawn at Substack's column width (1440 pixels) or wide (2200), light or dark, with the panel's sources, any dispute, and the title and address of the interactive version under it. Tables say how many rows they leave out, timelines how many events. Maps keep their basemap and key.
- Each picture can be copied straight into the Substack editor, or saved; **Save everything** gives a .zip of the pictures, a share picture and a post kit.
- The **post kit** lists, for each picture, its file, a link to its panel on the live page, alt text (with the chart's numbers), and a caption.
- Videos from YouTube or Vimeo, and Spotify, SoundCloud and Datawrapper embeds in media panels, go in as links, which Substack embeds by itself.
- A **share picture**, 1200 × 630: title, summary, the first three figures, byline and address. For link previews, and as a Substack post's social image.
- **Embed on another site** (File menu). Embed code for the whole dashboard, one section, or one panel, in the reader's colors or always light or dark. One version grows and shrinks to fit; one is the frame alone, for sites that strip scripts.
- A published page opened with `?embed=p3`, `?embed=section:money` or `?embed=all` shows just that, without the app bar, with a link to the full dashboard.
- **Page & style → Sharing:** the published address and the share picture. An exported page now carries its own title and summary, and with an address, link-preview tags (Open Graph and Twitter cards), a canonical link, and a pointer to an `oembed.json`, which the embed dialog saves.
- Dashboard files keep `meta.url` and `meta.share`; files from earlier versions open as they are.

## 1.2.2 — 25 November 2026

- **About this tool.** The version number beside the name opens a box with a quick start, what’s new in the last three versions, and where the tool comes from. It opens by itself on a first visit and once after each update, never in a published page.
- Published by [Zero History](https://zerohistory.net/), and also served at [zerohistory.net/tools/dashboards](https://zerohistory.net/tools/dashboards/). The GitHub Pages address keeps working.
- The README opens with a quick start and a screenshot.

## 1.2.1 — 25 October 2026

- **Text in tables wraps.** Headers wrap as well as cells, and long links and file names break to fit, so a table stays inside its panel. Two other choices per table: shorten long text to two, three or five lines, with **more** to read it all, or keep each cell to one line, cut off with an ellipsis, with the full text shown on hover.
- **Tables in narrow panels show each row as a card,** its values listed under their column names. Tables with more columns switch sooner. A table can keep its columns and scroll sideways instead.
- A table that scrolls sideways shows a shadow on the side with more to see.
- **The row editor wraps long text** inside its cells, up to about seven lines before the cell scrolls. **Wrap long text** turns it off.

## 1.2 — 24 October 2026

- **Media panels.** A picture; a gallery shown as a grid, a slideshow or a sideways strip; a before-and-after slider for two pictures of one place; video from YouTube, Vimeo, the Internet Archive or a video file; a sound file; or an embedded page (Datawrapper, Flourish, Spotify, SoundCloud, Google Maps, published Google Sheets, Docs and Slides, or any https page).
- Each picture, video or recording has its own caption, credit, date, place and source. Sources are numbered in the caption and listed under the panel.
- Pictures enlarge when pressed; a gallery steps through with the arrow keys.
- Videos and embedded pages wait as a plain box until the reader presses play, so nothing loads from the other site before that. YouTube plays through its no-cookie address. Embedded pages run in a sandboxed frame.
- Key moments a reader can jump to, and a transcript or translation under the player.
- Media can be a file that sits next to the published page (`media/clip.mp4`). While editing, a copy on your computer plays in its place. The export lists the files to upload.
- **Layout:** widths in twelfths, adding a quarter and three quarters; panels one, two or three rows tall; a frame for each panel (card, shadow, flat, tinted, or none); gaps filled or the order kept; sections as tabs or one long page with links that follow along; a header picture above, beside or behind the title.
- **Check** flags media with no source, pictures with no description, video links the tool cannot play, and files that must sit next to the page.
- Dashboard file format 3: `span` is in twelfths, with `rows` and `frame` on panels, `style.flow`, `style.sections` and `meta.cover`. Files from 1.0 and 1.1 open as they are.

## 1.1 — 23 October 2026

- **Real maps.** Data maps draw on a zoomable basemap (light, dark, streets, bright or dark blue; or the built-in outline), with labels kept clear of each other and a box of details and sources when a point is clicked. Maps made in the OSINT Map Builder open as panels with their symbols, arrows, areas, key and numbered citations.
- **New charts:** scatter plots (with size, color and a trend line) and pie or donut charts. Bars can be split by a second column into stacked, side-by-side or 100% bars. Line charts can be drawn as shaded, stacked, or 100% areas, with smooth curves and dots.
- **Chart options:** axis titles and ranges, value labels, reference lines, dated notes on the time axis, colors (one color, a color per series, or one bar highlighted), bar thickness, height, decimals.
- **Text:** Markdown headings, lists, quotes and rules; pictures, uploaded or linked, with captions; six looks (plain, section heading, note, key finding, caution, pull quote). Section introductions and the summary take Markdown too.
- **Layout tab:** drag panels into place and across sections, resize them by their edge, in sixths of the row.
- **Page & style:** accent color, title font, header alignment, page width, panel style, spacing, and whether to show the counts under the title.
- **Data:** paste a table, load a CSV from a link, or type one in; edit rows and columns in place.
- Figures can carry a change line and their own color.
- Dashboard file format 2. Files from 1.0 open as they are.

## 1.0 — 22 October 2026

First release.

- **Panels:** figure, line chart, bar chart, table, map, timeline, and text, laid out in a three-column grid with sections as tabs.
- **Data:** read from CSV, tab- or semicolon-separated files, with column types guessed and editable. Citations work for a whole data set or row by row through `source_id`, `locator`, and `quote` columns.
- **Under every panel:** sources as OSINT Style Guide footnotes, a table of the plotted numbers, and a CSV download.
- **Disputes and gaps,** linked to panels.
- **Check tab:** lists everything to fix across the dashboard.
- **Opens:** dashboard files, CSV data, OSINT Timeline Builder timelines, and OSINT Citation Generator source lists.
- **Exports:** a publishable single-file page, a Citation Generator source list, and Markdown footnotes.
- **Built in:** map outlines from Natural Earth 1:110m, so the page makes no outside requests.
- Dashboard file format 1.
- `dashboard-spec.md`: instructions for AI assistants that write dashboard files.
- Example: *Silk Road, by the Numbers*, built from the *United States v. Ulbricht* record.
