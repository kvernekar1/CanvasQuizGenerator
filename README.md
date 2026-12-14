# CanvasQuizGenerator

Converts PDF and Word quizzes into QTI packages that import straight into Canvas.

**Live:** https://canvasquizgenerator-609c82e3a0cb.herokuapp.com/

## Impact
Cut one teacher's quiz setup time by 99%. Started with one teacher; now rolling out across my high school.

## How it works
1. Upload a PDF quiz.
2. The server extracts the text and uses Gemini to turn it into structured questions (multiple choice, free response, matching, and true/false).
3. It builds a QTI package from those questions.
4. Download the package and import it into Canvas (Settings → Import Course Content → QTI .zip file).

No account needed. Uploaded files are deleted after conversion. Quiz text is sent to Google's Gemini API to be parsed.

## Limitations
Works only for quizzes without images or tables.
