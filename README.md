# CanvasQuizGenerator

Converts PDF and Word quizzes into QTI packages that import straight into Canvas.

**Live:** https://canvasquizgenerator-609c82e3a0cb.herokuapp.com/

## Impact
Cut one teacher's quiz setup time by 99%. Started with one teacher; now rolling out across my high school.

## How it works
1. Drop in a PDF or DOCX quiz.
2. The app parses the questions and answer choices and builds a QTI package.
3. Download the package and import it into Canvas (Settings → Import Course Content → QTI .zip file).

Everything runs in the browser. Files never leave your computer, and no account is needed.

## Limitations
Works only for quizzes without images or tables.

## Tech
[JavaScript, HTML, CSS, plus your PDF/DOCX parsing libraries, e.g. pdf.js, mammoth.js]
