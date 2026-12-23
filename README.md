# Workout Poster Builder

A standalone, local browser app for composing an A4 Korean workout poster. It has no package installation, network requests, image-generation service, or AI dependency. Text is entered into the form; no sample workout data is included.

## Run

Open `index.html` in a current desktop browser. If your browser restricts local files, run a static server from this folder:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Use

Enter the poster title and up to two footer topic headings. Each heading describes the checkbox cards below it and does not have a checkbox; the first heading is required, and the second is optional. Add 1–6 check cards across the topics using the add buttons under each heading. The blue footer height adjusts to the topic headings and card rows. Put one numbered instruction on each line. Wrap only the words that should be bold in `**double asterisks**`. Optional exercise subtitles can be left blank.

The preview updates as you type. Missing fields, unmatched emphasis markers, and text that cannot fit the fixed layout are shown as errors; PNG export stays disabled until the content fits. Export is a 1654 × 2339 PNG. The browser uses installed Noto Sans CJK KR or Pretendard fonts when available, with system sans-serif fallbacks.
