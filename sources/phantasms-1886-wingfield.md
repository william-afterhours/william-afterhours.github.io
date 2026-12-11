---
title: "Phantasms of the Living (1886) and case 23 (Wingfield): sources and access notes"
updated: 2026-12-11
---

# *Phantasms of the Living* (1886) — access notes and the case 23 checks

Summary of what was opened for [[CA-FR-1880-wingfield]], how, and what was searched and not found, so that none of it has to be done again.

## 1. The book

- E. Gurney, F. W. H. Myers, F. Podmore, *Phantasms of the Living*, 2 vols, London: Rooms of the Society for Psychical Research; Trübner and Co., 1886. Public domain.
- archive.org `phantasmsoflivin001gurn` (vol. I) and `phantasmsoflivin02gurn` (vol. II), Countway Library of Medicine copies. Full text `<id>_djvu.txt` (≈2.3 MB and 2.7 MB) downloads without restriction.
- **Finding the leaf of a page:** the in-book search API returns leaf numbers directly:
  `https://<server>/fulltext/inside.php?item_id=<id>&doc=<id>&path=<dir>&q=<phrase>` (server and dir from `/metadata/<id>`). Then the page image:
  `https://<server>/BookReader/BookReaderImages.php?zip=<dir>/<id>_jp2.zip&file=<id>_jp2/<id>_NNNN.jp2&id=<id>&scale=2` (1023 × 1644 px at scale 2).
- Case 23 = vol. I pp. 199–202 = leaves 287–290. Introduction §15 (foundation of the SPR in 1882, Literary Committee's appeal) = p. lxi.

## 2. How the case was chosen (2026-12-11)

Searched both volumes (Python regex over the normalised djvu text) for: the editors having seen an original (`we have seen the …`, `post-mark`), diary or note-book entries, letters written before the news, and letters that "crossed". About 55 windows read. Results:

| Case | What the document is | Why not chosen / chosen |
|---|---|---|
| 21 Keulemans (1883) | Postmarked letter sent before the news, seen by Gurney | Not a death: a baby's fall out of bed, unhurt |
| 23 Wingfield (1880) | Own note-book entry, dated, before the news; inspected by Gurney | **Chosen.** Death confirmed in independent records |
| 197 Bird / "Mountain Jim" (1874) | Note made with a companion; diaries promised, not shown | Timing 8 h after or 16 h before the death; diaries not seen. Lead |
| 516 Chandler (1853) | Crossed letters | Not seen; account 30 years later |
| Connolly (supplement) | Crossed letters | Lost |
| 702 Griffin (1882, Jamaica) | A friend's diary entry made at once (third party!) | The diary was never obtained (the friend in America). Would be a V2 candidate if found; not traceable |
| Field (1873, New Zealand) | The percipient's diary in New Zealand | Not seen by the editors |
| Runciman | Note | Lost |

## 3. Checks of the death of Richard Baker Wingfield-Baker

- **London Gazette** issue 24865, p. 4059 (notice dated 16 July 1880): "who died on the 25th day of March, 1880". The page PDF downloads from `https://www.thegazette.co.uk/London/issue/<issue>/page/<page>/data.pdf`; the HTML page is a viewer without the text. Text extracted with macOS PDFKit (a three-line Swift script; `pypdf` and `pdftotext` are not installed).
- **FreeBMD** deaths, June quarter 1880: BAKER, Richard Baker W, 79, Sherborne, 5a 233. The search form needs the hidden fields `db` and `v` read fresh from the form page for each session (a POST with empty values returns the form again). Year limits are still ignored; filter by the quarter headers.
- **Not found:** the date of the hunting fall. *The Annual Register* for 1880 (archive.org `in.ernet.dli.2015.13398`) has no entry. Welsh Newspapers Online search returns HTTP 403 to scripts. *The Times* and the *Essex Independent* are behind paid archives; used only as Gurney reports them.
- Wikipedia "Richard Wingfield-Baker" (lead only): born 1802; half-brother Frederick among the children of William Wingfield's second marriage.

## 4. The 1887 dispute

- A. Taylor Innes, "Where are the Letters? A Cross-Examination of certain Phantasms", *The Nineteenth Century* 22, August 1887, pp. 174 ff. The only scan found (archive.org `in.ernet.dli.2015.21431`, Digital Library of India) has the article to p. 182 only; the pages with the remark on case 23 are missing. Read: the opening anecdote (crossed letters that no one kept) and the criterion (pp. 177–178): a record retained by the writer "proves little"; a document "issued" before the news is conclusive; among the book's first-hand cases, "Not one".
- E. Gurney, "Letters on Phantasms: A Reply", same volume, October 1887, pp. 522 ff. Case 23 at pp. 526–527 (quotes Innes: "weakened rather than supported by his documentary evidence"; answers with the two-names argument). Counter-examples offered on p. 524: cases 21, 685 (a hypnotic experiment) and 197.
- F. Podmore, *Studies in Psychical Research*, 1897, pp. 242–243 (archive.org `studiesinpsychi00podmgoog`): retells case 23; no new facts.
