# AiWomen - דף הבית (עמוד נחיתה)

זהו עותק עצמאי (standalone) של עמוד הבית של [aiwomen.co.il](https://www.aiwomen.co.il) - קובץ HTML אחד עם כל ה-CSS וה-JS בתוכו, ותיקיית תמונות. אפשר לערוך הכול בלי שום התקנה.

## איך פותחים ורואים את העמוד

לחיצה כפולה על `index.html` - הוא נפתח בדפדפן. זהו.
(צריך חיבור לאינטרנט בשביל הפונטים מ-Google Fonts; שאר הדף, כולל התמונות, עובד לוקאלית.)

## איך עורכים

- **טקסט ותוכן** - הכול נמצא בתוך `index.html`. חיפוש על המילה שרוצים לשנות, עריכה, שמירה, רענון הדפדפן.
- **עיצוב (צבעים, גדלים, מרווחים)** - ה-CSS נמצא בתוך תגית ה-`<style>` בראש הקובץ.
- **תמונות** - יושבות בתיקיית `assets/`. אפשר להחליף קובץ באותו שם, או להצביע על קובץ חדש דרך ה-`src`.
- **אנימציות / התנהגות** - ה-JavaScript נמצא בתוך תגית ה-`<script>` בתחתית הקובץ.

עורך מומלץ: [VS Code](https://code.visualstudio.com/) (חינמי). אפשר גם כל עורך טקסט.

## מבנה התיקייה

```
index.html        העמוד המלא - HTML + CSS + JS בקובץ אחד
assets/           כל התמונות והאייקונים
  logos/          לוגואים של הכלים (ChatGPT, Claude, Make וכו')
```

## הערות

- קישורי הניווט וכפתורי ההרשמה מצביעים על האתר החי ב-`aiwomen.co.il` - לחיצה תעביר לאתר האמיתי.
- הסרטון בראש העמוד נטען מ-embed חיצוני (צריך אינטרנט).
- זהו snapshot של העמוד מ-2026-06-05. שינויים כאן לא משפיעים על האתר החי - זה משטח עבודה לעריכה והצעות.

---

This is a standalone snapshot of the AiWomen homepage: one self-contained `index.html` (HTML + CSS + JS inlined) plus an `assets/` image folder. Open `index.html` in any browser to preview, edit it in any text editor. Internal links point to the live site. Editing here does not affect the live website.
