# NSW-Planning-Resources

Plan for Tomorrow's library of NSW planning law and guidance, converted to Markdown so people and the Grok bots can read it, search it and quote it exactly. The wording of every Act, Regulation, SEPP, LEP and DCP is copied word for word from the source (checked by the converters); nothing is summarised or reworded. Rules for converted files are in `CONVERSION_GUIDE.md`.

Last updated 5 Dec 2026. The live copy of this file is in the WSL repo (`~/NSW-Planning-Resources`); Markdown Synchronisation copies it to SharePoint.

## Folder map

Every title folder has numbered `.md` files (`00-title.md`, `01-part-1-...`, ...) and, for most, a `current_from` date in its front matter. The top of each folder below has a generated `_index.md` listing every title in it (title, ID, current-from date, number of files, date last published).

| Folder | What is in it | Source | Fed by (runner) and drop folder |
|---|---|---|---|
| `act/` | NSW Acts (one folder each) plus three Commonwealth Acts (Disability Discrimination 1992, EPBC 1999, Native Title 1993) | NSW: XML from legislation.nsw.gov.au. Commonwealth: Word files from legislation.gov.au | **ACT XML to MD Conversion** - drop in `Python Scripts\ACT_xml_to_md`. The three Commonwealth Acts have no runner; they were converted once by hand. |
| `regulation/` | NSW Regulations (one folder each) | XML from legislation.nsw.gov.au | **REGS XML to MD Conversion** - drop in `Python Scripts\REGS_xml_to_md` |
| `sepp/` | State Environmental Planning Policies | XML from legislation.nsw.gov.au | **SEPP XML to MD Conversion** - drop in `Python Scripts\SEPP_xml_to_md\XML-new` |
| `lep/` | Local environmental plans, one folder per plan, split into Parts, Schedules and the Dictionary | XML from legislation.nsw.gov.au | **LEP XML to MD Conversion** - drop in `Python Scripts\LEP_xml_to_md\XML-new` |
| `dcp/` | Council development control plans, one folder per DCP, chapter by chapter | Council PDFs (and council web pages) | **DCP PDF to MD Conversion** - drop a folder per DCP in `Python Scripts\DCP_pdf_to_md\DCP-new`. Questions come to Teams as cards; files wait in `Check` / `Checked`. `dcp/_register-feed.json` feeds the DCP Register flow. |
| `instrument/` | Standard Instrument (Principal LEP) and the Standard Instrument LEPs Order 2006 | XML from legislation.nsw.gov.au | No runner of its own today |
| `principles/` | Land and Environment Court planning principles, by topic | NSW Land and Environment Court | No runner; has its own `_index.md` and `_register-feed.json` |
| `guide/` | Guides (Apartment Design Guide, complying development guides, Pattern Book, land use matrix and so on) | PDFs from NSW Government | No runner. PDFs live in SharePoint only; the repo holds the generated `_index.md` and any `.md` |
| `ncc/` | National Construction Code volumes and related standards | PDFs from the ABCB | No runner. PDFs live in SharePoint only; the repo holds the generated `_index.md` |
| `_flow-data/` | Payload and log files used by one-off Power Automate flows (register loads) | Generated | Not planning content |
| `CONVERSION_GUIDE.md` | How documents are converted and laid out | - | - |

## How a document gets here

1. **Drop.** Tania downloads the file(s) from the source herself and drops them in the runner's drop folder (table above, all under `01 Business Operations\Python Scripts\` on her PC). Then she walks away.
2. **Convert.** A Windows task on her PC checks the drop folder every 10 minutes (it exits in about a second when there is nothing there). It converts the file, checks the result against the source word for word, and publishes the `.md` files into this repo (WSL). Anything it cannot publish waits in the runner's `Check` folder or goes to `XML-failed` with a note; pictures needing typed text wait for that text.
3. **Nothing is lost.** Files a new version replaces or no longer has are moved to the runner's `old-version` folder, never deleted. The dropped XML is kept in `XML-processed`.
4. **Sync.** **Markdown Synchronisation** (hourly) copies new and changed files to SharePoint `00 NSW-Planning-Resources`. **Git push** (hourly) commits the new and changed `.md` and images and pushes them to GitHub.
5. **Notice.** Acts and Regulations post one line to Teams "NSW Resources - Updates" (in the 11:45 digest) when something is published or waiting.

### Drop what, exactly

| Kind | Drop |
|---|---|
| Act, Regulation, SEPP, LEP | the XML as downloaded (`act-2016-063_2026-12-01.xml`, `sl-2022-0811_2026-12-02.xml`, `epi-2021-0714_2026-10-29.xml`), the PDF if you have it, and the pictures (for example `g1.gif`) if it has any. Straight in the drop folder, or one sub-folder per title. |
| DCP | a folder per DCP containing the council's PDF(s) (named for the DCP); the converter asks its questions in Teams |

## PDFs and pictures

**PDFs are never kept in git** (`.gitignore` has `*.pdf`, and Git push refuses to commit one). They stay in SharePoint `00 NSW-Planning-Resources`, in the same folder as the `.md` of their title. Act and Regulation pictures are also kept in SharePoint only; SEPP pictures sit beside the SEPP's `.md` in the repo.

## Legislation.nsw.gov.au is never fetched automatically

legislation.nsw.gov.au has a bot blocker. **Nothing visits it automatically or for a quick check: not the PC runners, not Power Automate, not the Grok bots, not a script on the box.** Tania supplies every XML and PDF herself (she follows changes in Feeder), and the runners only read files she drops. A link cannot be dropped instead of a file.

## Indexes

Each `_index.md` at the top of `act`, `regulation`, `sepp`, `lep`, `dcp`, `instrument`, `guide` and `ncc` is **generated** by `Python Scripts\build-indexes\build_indexes.py`. Do not edit it by hand: the next change replaces it (the old copy goes to `build-indexes\old-version`). The Act and Regulation runners refresh theirs right after they publish; the hourly Markdown Synchronisation step refreshes all of them before it syncs, which also covers SEPP, LEP and DCP. The per-plan `_index.md` files inside `lep/` and `dcp/` are written by those converters and are not touched.

## More

The Grok README (`01 Business Operations\grok\README.md`) records every runner, task, flow and change, including what each one makes redundant.
