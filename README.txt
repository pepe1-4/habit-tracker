# המעקב שלי

קבצים:
- index.html
- manifest.json
- service-worker.js
- icons/icon-192.png
- icons/icon-512.png

## הפעלה מהירה במחשב
פתח PowerShell בתוך התיקייה והריץ:

python -m http.server 8000

לאחר מכן פתח:
http://localhost:8000

## התקנה בטלפון
כדי להתקין כ-PWA, העלה את התיקייה לשירות HTTPS כגון GitHub Pages או Netlify.
לאחר פתיחת האתר בטלפון ב-Chrome:
תפריט > הוספה למסך הבית / התקנת אפליקציה.

הנתונים נשמרים מקומית בדפדפן באמצעות localStorage.
מומלץ לבצע ייצוא גיבוי מדי פעם מתוך מסך "עריכה".
