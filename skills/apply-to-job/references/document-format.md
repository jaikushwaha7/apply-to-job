# Default document format

ATS-safe, Word-compatible documents that also look good to a human reader.

## File type
Word-compatible HTML saved as `.doc` (opens in Word and Google Docs, exports to PDF). If the user asks for `.docx` or PDF, use the matching skill instead.

## Page
- A4
- Margins: CV `1.1cm 1.35cm 0.95cm 1.35cm`, cover letter `1.5cm 1.9cm 1.3cm 1.9cm`
- Font: Aptos 9.5pt (fallback Calibri, Arial), left-aligned, no justification
- Colours: accent `#156082`, tint `#C1E4F5`, shade `#0A2F40`
- Headings as real `<h1>/<h2>/<h3>` with `mso-style-name` (Heading 1–3), so Word's Design themes apply

## CV
- Section order: Professional Summary → Technical Skills → Professional Experience → Selected Projects → Education → Publications, Certifications & Awards
- Exception: for founding-engineer or research roles, Projects may sit above Experience. Note the deviation in the application note.
- Title line under the name = the posted job title, exactly
- No tables, columns, text boxes, icons or images (ATS parsers drop them)
- At most 2 pages

## Cover letter
- One page, ~450–550 words
- H3 sections, e.g. *Why this role* · *What I bring* · *Where I am short* · *Availability*
- Opening line names the role and one concrete reason for fit; if a hard gate exists, it is named here
- No "I am writing to express my interest", no "passionate"
- 6–8 bolded phrases for skimmers
