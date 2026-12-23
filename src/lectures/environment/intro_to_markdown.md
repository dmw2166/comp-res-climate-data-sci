# Intro to Markdown

Markdown is a way to write formatted text (headings, lists, links, pictures) in a plain text file, using a few ordinary characters as markup.
You type `# Results` and get a heading. You type `**important**` and get **important**.

You will use it all the time in this course:

- The text cells in a Jupyter notebook are Markdown.
- GitHub displays any file called `README.md` as the front page of a repository.
- Your answers to several assignments are Markdown files.
- This whole book is written in it.

A Markdown file is a text file whose name ends in `.md`.

## Writing and previewing in JupyterLab

1. In the file browser, choose **File → New → Markdown File**, or make an empty file in the terminal with `touch Readme.md` and double-click it.
2. Type your text in the editor.
3. Right-click anywhere in the editor and choose **Show Markdown Preview**. The formatted version opens beside the editor and updates as you type.

In a notebook, change a cell from "Code" to "Markdown" with the drop-down menu in the toolbar (or press `Esc` then `M`), type, and run the cell to see it formatted.

## Headings

Start a line with one or more `#` characters and a space. More `#`s make a smaller heading.

```markdown
# The title of the document
## A section
### A subsection
```

Use one `#` heading per document, for the title, and `##` for the sections under it.

## Paragraphs

Leave a **blank line** between paragraphs. A single line break in the file does not start a new paragraph, so you can break long lines wherever you like.

```markdown
This is the first paragraph.
This sentence is still part of it, even though it is on a new line.

This is the second paragraph.
```

This is the first paragraph.
This sentence is still part of it, even though it is on a new line.

This is the second paragraph.

## Bold, italics and code

```markdown
Sea level is *rising*, and the rate is **accelerating**.
The file is called `co2_mm_mlo.csv`.
```

Sea level is *rising*, and the rate is **accelerating**.
The file is called `co2_mm_mlo.csv`.

Backquotes (`` ` ``) mark text as code. Use them for file names, commands and anything else the reader should type exactly.

## Lists

Start each line with `-` for a bulleted list, or with a number and a period for a numbered list. Indent by four spaces to nest one list inside another.

```markdown
- Columbia University
- Lamont-Doherty Earth Observatory
    - Geochemistry
    - Ocean and Climate Physics

1. Download the data
2. Look at the header
3. Make a plot
```

- Columbia University
- Lamont-Doherty Earth Observatory
    - Geochemistry
    - Ocean and Climate Physics

1. Download the data
2. Look at the header
3. Make a plot

Leave a blank line before the first item of a list.

## Links

Put the text to show in square brackets and the address in round brackets, with no space between them.

```markdown
I studied at [Columbia University](https://www.columbia.edu).
```

I studied at [Columbia University](https://www.columbia.edu).

A link can go inside a list item, which is how you make a list of linked names:

```markdown
- [Columbia University](https://www.columbia.edu)
- [NASA GISS](https://www.giss.nasa.gov)
```

- [Columbia University](https://www.columbia.edu)
- [NASA GISS](https://www.giss.nasa.gov)

## Images

An image is written like a link with an exclamation mark in front. The text in square brackets is a description, shown if the picture cannot be loaded and read aloud by screen readers.

```markdown
![Hurricane Sandy from space, October 29, 2012](../figures/sandy_modis.jpg)
```

![Hurricane Sandy from space, October 29, 2012](../figures/sandy_modis.jpg)

The part in round brackets says where the picture is. There are two choices:

- **A file of your own.** Give the path to the file from the Markdown file. If the picture is in the same folder, that is only its name: `![My photo](photo.jpg)`. To get a picture from your laptop onto the JupyterHub, drag it into the JupyterLab file browser.
- **A picture on the web.** Give its full address: `![A photo](https://example.org/photo.jpg)`. This breaks if the other site ever moves the picture.

```{warning}
If you use a file of your own in a Git repository, you must `git add` and commit the picture as well as the Markdown file. Otherwise it will show on your computer and be missing on GitHub.
```

## Code blocks

For several lines of code or commands, put a line of three backquotes before and after. Naming the language after the first three backquotes colors the code.

````markdown
```bash
cd ~/assignments
git status
```
````

```bash
cd ~/assignments
git status
```

In your homework answers, put every command you show in a code block. It keeps characters like `*` and `_` from being taken as formatting.

## Tables

Separate columns with `|`. The second line, made of dashes, separates the header from the rows.

```markdown
| Station | Country | Record begins |
|---------|---------|---------------|
| Mauna Loa | USA | 1958 |
| Cape Grim | Australia | 1976 |
```

| Station | Country | Record begins |
|---------|---------|---------------|
| Mauna Loa | USA | 1958 |
| Cape Grim | Australia | 1976 |

The columns do not have to line up in the file.

## Quotations and rules

```markdown
> We choose to go to the Moon.

---
```

> We choose to go to the Moon.

---

A line starting with `>` is a quotation. Three dashes on a line of their own draw a horizontal rule.

## Equations

In Jupyter notebooks, in this book and on GitHub, you can write mathematics between dollar signs, using [LaTeX](https://en.wikibooks.org/wiki/LaTeX/Mathematics) notation.

```markdown
The Stefan-Boltzmann law is $F = \sigma T^4$.
```

The Stefan-Boltzmann law is $F = \sigma T^4$.

## A complete example

Here is a short document that uses most of the above. Type it into a file called `Readme.md` and look at the preview.

````markdown
# Mauna Loa Observatory

![The observatory](mlo.jpg)

Mauna Loa Observatory has measured atmospheric **carbon dioxide** since 1958.
It is run by [NOAA](https://gml.noaa.gov/obop/mlo/).

## What is measured

- Carbon dioxide
- Methane
- Aerosols

## Getting the data

```bash
curl -O https://gml.noaa.gov/webdata/ccgg/trends/co2/co2_mm_mlo.csv
```
````

## Things that go wrong

- **No space after the `#`.** `#Heading` is not a heading. `# Heading` is.
- **No blank line.** A list or a heading that follows a paragraph with no blank line between them may be run into the paragraph.
- **A space between the brackets of a link.** `[text] (address)` does not work. `[text](address)` does.
- **The picture is missing on GitHub.** You did not add the image file to the repository, or the path to it is wrong. File names are case-sensitive: `Photo.JPG` and `photo.jpg` are different files.

## Learning more

- [Markdown Guide: Basic Syntax](https://www.markdownguide.org/basic-syntax)
- [GitHub's guide to writing on GitHub](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
