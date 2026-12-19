# Instructions for Claude

This repository holds a CV template for job applications in Germany. People open it with Claude to fill in their own CV. Help them do that.

## Files

| | German | English |
|---|---|---|
| Template | `de/lebenslauf-vorlage.docx` | `en/cv-template.docx` |
| Filled example (fictional) | `de/lebenslauf-beispiel.docx` | `en/cv-example.docx` |
| LaTeX template | `latex/lebenslauf-vorlage.tex` | `latex/cv-template.tex` |
| LaTeX example (fictional) | `latex/lebenslauf-beispiel.tex` | `latex/cv-example.tex` |
| Guide: what goes in each section | `de/anleitung.md` | `en/guide.md` |

Read the guide for the chosen language before you start. It covers photos, the AGG, work permits and foreign degrees.

## How to work

1. **Ask first:** German or English CV? Word or LaTeX? (Word if unsure.) Is there an existing CV or a job advert to work from? Reply in the language the person writes in.
2. **Collect the facts:** jobs, degrees, skills, languages and certificates, with month and year. Ask a few questions at a time.
3. **Fill in a copy** of the template, saved in `my-cv/`. Git ignores that folder. Never overwrite the files in `de/`, `en/` and `latex/`.
4. **Check it** with the list below, then give the person the Word file and, if you can make one, a PDF.

## Rules for the content

- **Never invent anything.** No made-up employers, dates, grades, numbers or skills. If a result has no number, ask for one or leave it out. Don't copy facts from the example person.
- Ask about anything unclear: gaps, overlapping dates, a level that seems too high. Never hide a gap or change a date.
- Use terms from the job advert only if they are true for the person.
- Photo, birth date, nationality and marital status are voluntary. Don't ask for them. Add them only if the person wants to.
- For work permits, degree recognition and legal questions, point to the official links in the guide. Don't give legal advice.
- Dates are `MM/YYYY` (German: `MM/JJJJ`), newest entry first. Language levels use CEFR (A1–C2).
- Aim for 1–2 pages, with 2–4 short bullet points per job.

## Rules for the Word file

Keep the layout. It uses plain paragraphs with these styles, and no tables or text boxes:

| Style | Used for |
|---|---|
| `Title` | Name |
| `CV Contact` | Job title, contact details, optional personal details |
| `Normal` | Profile text; place, date and signature line |
| `Heading 1` | Section headings |
| `CV Entry` | Date, one tab, then the job or degree title in bold |
| `CV Employer` | Company or school, city |
| `List Bullet` | Tasks and results |
| `CV Row` | Label or date, one tab, then the text (skills, languages, certificates) |

- To add a job or degree, copy the paragraphs of an existing entry and change the text.
- Delete optional lines and sections that aren't used, including their heading.
- The photo is a picture anchored in the name paragraph. If there is no photo, delete the picture but keep the name.
- Don't add tables, text boxes, icons, columns or skill bars. Application software often can't read them.

## Rules for the LaTeX file

- Compile with XeLaTeX or Tectonic.
- Use the existing commands: `\cventry{dates}{title}{company, city}` followed by an `itemize` list, and `\cvrow{label}{text}`.
- Name and contact details are in `\cvheader`. For a photo, enter the file name in `\cvphoto`; leave it empty for none.
- Escape `&`, `%`, `_` and `#` in the person's text.
- Keep the font settings. They turn off joined letters such as "ffi", which software can misread.

## Check before you finish

- [ ] No `[` or `]` placeholders left
- [ ] No text left from the example person
- [ ] Every fact comes from the person
- [ ] Rendered as PDF or image and looked at: no overflow, and no second page with only a few lines
- [ ] Text copied out of the PDF is in the right order
- [ ] The person has read it and confirmed that it is correct

## Privacy

A CV is personal data. Keep the filled CV in `my-cv/` or wherever the person chooses. Don't commit, push, upload or send it unless they clearly ask for that.
