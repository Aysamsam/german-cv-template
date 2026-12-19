# CV template for Germany (Lebenslauf)

A free Word and LaTeX template for job applications in Germany, in **German** and **English**. It is a tabular CV with the newest entry first, made with plain text and standard headings so that both people and applicant tracking systems (ATS) can read it.

*Deutsche Kurzfassung: [siehe unten](#deutsch).*

## Download

| | German | English |
|---|---|---|
| **Template** (Word) | [lebenslauf-vorlage.docx](de/lebenslauf-vorlage.docx?raw=true) | [cv-template.docx](en/cv-template.docx?raw=true) |
| Template (PDF preview) | [lebenslauf-vorlage.pdf](de/lebenslauf-vorlage.pdf) | [cv-template.pdf](en/cv-template.pdf) |
| **Filled example** (Word) | [lebenslauf-beispiel.docx](de/lebenslauf-beispiel.docx?raw=true) | [cv-example.docx](en/cv-example.docx?raw=true) |
| Filled example (PDF) | [lebenslauf-beispiel.pdf](de/lebenslauf-beispiel.pdf) | [cv-example.pdf](en/cv-example.pdf) |
| **Template** (LaTeX) | [lebenslauf-vorlage.tex](latex/lebenslauf-vorlage.tex) ([PDF](latex/lebenslauf-vorlage.pdf)) | [cv-template.tex](latex/cv-template.tex) ([PDF](latex/cv-template.pdf)) |
| Filled example (LaTeX) | [lebenslauf-beispiel.tex](latex/lebenslauf-beispiel.tex) ([PDF](latex/lebenslauf-beispiel.pdf)) | [cv-example.tex](latex/cv-example.tex) ([PDF](latex/cv-example.pdf)) |
| **How to fill it in** | [Anleitung](de/anleitung.md) | [Guide](en/guide.md) |

To get everything at once, click **Code → Download ZIP** at the top of this page.

## Preview

| Template | Filled example |
|---|---|
| ![English CV template with placeholders](images/cv-template.png) | ![English example CV of a fictional person](images/cv-example.png) |
| ![German CV template with placeholders](images/lebenslauf-vorlage.png) | ![German example CV of a fictional person](images/lebenslauf-beispiel.png) |

The person, companies and schools in the example are made up.

## How to use it

1. Download the Word template in the language of the job advert.
2. Replace everything in `[square brackets]`. To add another job or degree, copy an existing entry and paste it below.
3. Delete every optional line you don't need. To remove the photo, click it and press Delete.
4. Read the [guide](en/guide.md), especially if you are applying from abroad or have a foreign degree.
5. Search for `[` to make sure no placeholder is left, then save as PDF: `Lastname_Firstname_CV.pdf`.

## LaTeX version

Same content and sections as the Word version, in a classic LaTeX look.

- **Overleaf:** create a blank project, replace the content of `main.tex` with the `.tex` file, and choose **XeLaTeX** as the compiler in the settings.
- **On your computer:** run `xelatex cv-template.tex`, or `tectonic cv-template.tex` with [Tectonic](https://tectonic-typesetting.github.io/).
- **Photo:** put the image next to the `.tex` file and enter its name in `\newcommand{\cvphoto}{}`. Leave it empty for no photo.
- Write `\&`, `\%`, `\_` and `\#` instead of `&`, `%`, `_` and `#`.

The files are tested with XeLaTeX. They also contain settings for pdfLaTeX, but that is not tested yet.

## Fill it in with Claude (optional)

The file [CLAUDE.md](CLAUDE.md) tells Claude how to fill in this template with you.

- **Claude Code:** download or clone this repository, open the folder and write: *"Help me fill in my CV."* Claude reads `CLAUDE.md` by itself.
- **Claude app or website:** upload `CLAUDE.md`, the Word template and the [guide](en/guide.md), then write: *"Follow CLAUDE.md and help me fill in my CV."*

Check every line yourself before you send it. Your CV contains personal data, so only share what you are comfortable with. Claude is not needed to use the template.

## Photo, birth date, marital status: do I need them?

No. They are voluntary. The [guide](en/guide.md#photo-and-personal-details) explains why.

## Deutsch

Kostenlose Word- und LaTeX-Vorlage für einen tabellarischen Lebenslauf, auf Deutsch und Englisch.

1. [Vorlage herunterladen](de/lebenslauf-vorlage.docx?raw=true).
2. Alles in `[eckigen Klammern]` ersetzen und nicht benötigte optionale Zeilen löschen.
3. Die [Anleitung](de/anleitung.md) lesen und den fertigen Lebenslauf als PDF speichern.

Mit Claude ausfüllen (optional): `CLAUDE.md`, Vorlage und Anleitung hochladen und schreiben: *„Folge CLAUDE.md und hilf mir, meinen Lebenslauf auszufüllen.“*

Person, Unternehmen und Hochschulen im Beispiel sind erfunden.

## Licence

[CC0 1.0](LICENSE): free to use, change and share, also commercially. No credit needed.

*Frei nutzbar, auch kommerziell. Keine Namensnennung nötig.*
