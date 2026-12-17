# Generate Song (CPU only) – יצירת שירים על CPU

Workflow של GitHub Actions שמייצר שיר (ווקאל + כלי) על CPU בלבד, בעזרת המנוע `ace-step.cpp`.

## איך מריצים

`Actions → Generate song (CPU only) → Run workflow` עם הפרמטרים:

| קלט | תיאור |
|---|---|
| `caption` | תיאור הסגנון/השיר (פרומפט) |
| `lyrics` | מילות השיר |
| `duration` | אורך השיר בשניות |

## מה ה-workflow עושה

הקובץ `.github/workflows/generate-song.yml`:

1. משכפל את `ServeurpersoCom/acestep.cpp`.
2. מתאים את `ACESTEP_THREADS` ומקמפל בנייה ל-CPU עם BLAS.
3. מוריד את מודלי ה-Q8_0 Turbo (כ-7.7GB).
4. מריץ `ace-lm` (יצירת מילים/תכנון) ואת `ace-synth` (סינתזת האודיו).
5. מעלה את תיקיית `out/` (קובצי MP3) כ-Artifact.

## הערות

- timeout של ה-job: 340 דקות.
- הורדת המודלים וההרצה על CPU אורכות זמן רב – הריצה עשויה להימשך שעות.
- אין צורך ב-GPU או במפתח API.
