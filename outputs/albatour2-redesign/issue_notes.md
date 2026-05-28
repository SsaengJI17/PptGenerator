# PPTX Generation Issue Notes

## Symptoms

- The first Python-generated file (`albatour2_redesigned_calcom.pptx`) passed ZIP/XML checks and could be opened by `python-pptx`, but Microsoft PowerPoint required repair or refused to open it through COM.
- A `pptxgenjs` rebuild initially passed package checks, but PowerPoint still refused to open the full 43-slide file.

## Confirmed Causes

1. `pptxgenjs` column chart output caused PowerPoint open failure in this local PowerPoint environment.
   - Minimal `pptxgenjs` horizontal bar chart opened correctly.
   - Decks failed when slide 29 and later slide 38 used `ChartType.col`.
   - Fix: use horizontal native bar charts (`ChartType.bar`) for these slides.

2. `pptxgenjs` native table output caused PowerPoint open failure on slide 42.
   - Decks opened through slide 41 and failed when slide 42 was included.
   - Fix: rebuild the schedule table as editable PowerPoint shapes and text boxes instead of `slide.addTable`.

3. The earlier `python-pptx` build had a common layout/text/shape combination that PowerPoint treated as repair-worthy.
   - XML parser and ZIP checks did not catch it.
   - Because `pptxgenjs` produced a stable openable file after the chart/table fixes, the Python path was abandoned.

## Working Rules For Future Decks

- After PPTX generation, always run a real PowerPoint open check, not just ZIP/XML validation.
- For `pptxgenjs` native charts, prefer `ChartType.bar` over `ChartType.col` unless column charts are separately tested in the current environment.
- Avoid `pptxgenjs` `slide.addTable` for final decks in this environment; use editable shape/text grids instead.
- Keep chart count and embedded workbook count equal when editable charts are required.

## Final Verified Output

- File: `albatour2_redesigned_calcom.pptx`
- Slides: 43
- Native chart parts: 7
- Embedded Excel workbooks: 7
- PowerPoint COM open check: passed without repair
- PowerPoint PNG export: 43 slides exported successfully
