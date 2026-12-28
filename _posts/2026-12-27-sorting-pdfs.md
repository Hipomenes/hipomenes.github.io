---
author: dhc
comments: false
layout: post
published: true
title: "Three Small Programs for Sorting PDFs"
---

My Downloads folder holds thousands of PDFs at any give time.
Articles, scanned books, syllabi, forms, drafts, and a million copies of the same documents.

This post describes three terminal programs for clearing a folder like that: `pdfrepeats`, `bibname`, and `pdfsort`.
I created this Python programs using Claude, through successive rounds of edits and extensions.
They are somewhat tailored to my needs, but then again my filing system is so simple that it should work for anyone, and the directory structure can be easily adapted.
The three programs run on the (Linux) terminal.

## Rationale

I keep my research library as simple as possible: one directory with all my PDFs and one BibLaTeX file.
There are no subfolders by author, year, or project. Just one single big folder and single big bibliographic file in a basic text format created that has been around since 1985 (I'm a firm believer in the **One Big Text File** philosophy. 
Every article, book or dissertation has an entry in the `.bib` file, and its PDF has the same name as the entry's **bibkey**.
This makes files very easy to find, and in Vim I have a custom key that opens the PDF for the bibkey under the cursor.
I write everything in Markdown, and `pandoc` uses the bibkeys to produce the notes and bibliography.

Long time ago I used to use Zotero (after the calamitous demise of Sente) then JabRef, which has the advantange of handling BibLaTeX natively. 
These days I rarely use bibliographic reference software, as I find that working appending chunks of text to a BibLaTeX file is easy enough.
The slow part is renaming PDFs and moving them from Downloads into that library.
Each PDF has to be opened, recognized, named, and given an entry.

The three programs split up that work:

1. `pdfrepeats` clears the repeated files.
2. `bibname` names the articles and books it can identify with certainty.
3. `pdfsort` shows me everything else, one PDF at a time, and I decide with a single key.

But first let me describe some basic principles.

## The bibkeys

A bibkey in unique code assigned to every bibliographic entry. I follow a naming scheme that provides enough information for me to get a sense of what the key is about, and is cogent enough to work as the associated PDF file name. *Dos pájaros de un tiro*.  
My bibkeys use the author's last name, the year of publication, and the first two significant words of the title, joined by a hyphen:

```
townsend2003burying-white
```

This is Camilla Townsend's article "Burying the White Gods: New Perspectives on the Conquest of Mexico."
Articles and prepositions are skipped, and accents are dropped.
The associated PDF is called `townsend2003burying-white.pdf`, so when I'm writing in Vim and I invoke the bibkey in a reference, I can also open the file with a keyboard shortcut. 

## Deleting repeated files

At any give time, 30% of the PDFs files in my Downloads folder are repeated files I've downloaded, or multiple versions of the same document. 
`pdfrepeats` looks through a folder (and subfolders, even though I rarely use these) for two kinds of repeated files.

- **Identical copies** have exactly the same contents, whatever they are called.
- **Older versions** have the same name apart from an ending such as `-1`, `(1)`, or `copy`, and nearly the same opening pages.

It keeps only newest file of each group. 

The program leaves a file alone if it has more pages than the newest version, if it is a scan with no text to compare, or if it finds highlights or notes in it.
It cannot detect every kind of highlighting, so the second list is worth reading closely.

## Batch file renaming

This works mostly for articles and books downloaded from online databases, journals, etc.  
The program `bibname` looks for a DOI, a JSTOR link, or an ISBN in each PDF, and asks Crossref or Open Library for the matching record.
It accepts the record only if the title and the author are also printed in the opening pages.
It can also name a book from its file name, when that name includes the author, title, year, and ISBN.

Some usages: 

```bash
bibname
bibname ~/some/folder
bibname -n 30
bibname --undo
```

- `-n 30` looks at only 30 PDFs, which is a good way to try it.
- `--undo` reverses the last run.

The PDFs it renames go to `~/Downloads/to-library`, while the bibliographic entries are added to `new-entries.bib` in the same folder. Only the DOI or ISBN is sent online, never the PDF.

This nifty little program recognized roughly a tenth of my files, which is not bad. 
Most of the rest had no identifier (the were poor scans or old publications). For those cases I created `pdfsort`.

## The Swiss Army Knife of PDF Sorting

`pdfsort` goes through a folder one PDF at a time.
The first two pages open side by side in Zathura, a minimalist PDF viewer, and the terminal shows the file name, the number of pages, and the first lines of text. It looks like this:

```
######........................  12 of 60

statement-2.pdf
21 pages, 0.4 MB, 2025-10-14

t teaching        a academia        p personal        d trash
r bibkey          k keep for later  s skip
o preview         z undo            q quit

          _  __              _
 _ __  __| |/ _|___ ___ _ _ | |_
| '_ \/ _` |  _(_-</ _ \ '_||  _|
| .__/\__,_|_| /__/\___/_|   \__|
|_|    one PDF at a time
```

And here are some options: 

```bash
pdfsort
pdfsort --new
pdfsort ~/some/folder
pdfsort --google
```

It starts with the oldest files, and `--new` starts with the newest.

| Key | What it does |
|---|---|
| `t`, `a`, `p` | Moves the PDF to `teaching`, `academia`, or `personal` in Documents |
| `r` | Gives it a bibkey and an entry, and moves it to `to-library` |
| `k` | Keeps it for later, in `~/Downloads/to-file` |
| `d` | Moves it to the Trash |
| `s` | Skips it |
| `o` | Opens the preview again |
| `z` | Undoes the last move, except to the Trash |
| `q` | Quits, and leaves the rest for next time |

### Making an entry

After `r`, the program asks for the author, title, year, and type of work, and fills in whatever it finds in the PDF.
The types are article, book, chapter, and dissertation.
The last question is the bibkey, which it suggests from the other answers.

- The Up arrow goes back one field.
- An empty year gives a key with `nd`, and `ca. 1580` marks the date as approximate.
- For an edited work, `(ed.)` after the name makes that person the editor.

These entries are short, because they have only what I typed.
Each one carries the keyword `needsRevision`, so I can search for that word later and complete them.
They are saved in their own file, `pdfsort-entries.bib`.

### Google Books

I have many early modern and nineteenth-century books that I downloaded over the years from Google Books, before the whole thing when under thanks to AI bots. 
`pdfsort --google` focuses only those.
Most of these PDFs have the title and author stored inside, so the program fills them in.
The preview opens at page 5, past Google's notice and near the title page, where I can check the year.
The program also asks for the volume and adds it to the key:

```
clavigero1844historia-antigua-v2
```

## Installing them

The three programs are here: [`pdfrepeats`]({{"/assets/pdf-programs/pdfrepeats" | absolute_url}}), [`bibname`]({{"/assets/pdf-programs/bibname" | absolute_url}}), and [`pdfsort`]({{"/assets/pdf-programs/pdfsort" | absolute_url}}).

They need Python 3, `poppler-utils`, and, for the previews, Zathura.
On Ubuntu or Debian:

```bash
sudo apt install poppler-utils zathura
```

Download the three files, then copy them to `~/.local/bin`:

```bash
mkdir -p ~/.local/bin
install -m 755 pdfrepeats bibname pdfsort ~/.local/bin/
```

`pdfsort` uses parts of `bibname`, so the two have to be in the same folder.

To use other folders instead of `teaching`, `academia`, and `personal`, change the names in the line that begins with `FOLDERS`, near the top of `pdfsort`.

## A basic sorting routine

This can be performed every now and then to keep things sorted and ready to be used in writing.

1. Run `pdfrepeats` and confirm the lists.
2. Run `bibname` to batch rename what can be batch renamed.
3. Run `pdfsort` for as long as you like, and press `q` to stop.
4. Import the two `.bib` files into your reference manager or append to your general `.bib` file. 
5. Move the PDFs from `to-library` to your library directory.
6. Delete the two `.bib` files, so that nothing is imported twice.
7. When you have time, search for `needsRevision` and complete those entries.

