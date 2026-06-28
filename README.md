# איתור מיקוד · דואר ישראל

מנשק מינימליסטי ל-API איתור המיקוד של דואר ישראל. שרת Node קטן (ללא תלויות)
מגיש דף חיפוש חי + משמש פרוקסי שעוקף את חסימת ה-CORS, וכולל תיעוד ודוגמאות קוד
(cURL, Python, PHP, Node.js, Ruby).

## הרצה

```bash
cd israelpost-zip
npm start
```

פתח את http://localhost:3000

> דורש **Node 18+** (משתמש ב-`fetch` המובנה). אין `npm install` — אפס תלויות.

## מבנה

```
israelpost-zip/
├── server.js          # שרת + פרוקסי (Node, ללא תלויות)
├── package.json
├── public/
│   └── index.html     # UI חיפוש + תיעוד + דוגמאות קוד
└── README.md
```

## ה-API (סיכום)

בסיס: `https://apimftprd.israelpost.co.il/mypost-zip/` — כל הקריאות GET, מחזירות JSON.
אימות: header `Ocp-Apim-Subscription-Key: 5ccb5b137e7444d885be752eda7f767a`.

| שלב | Endpoint | מחזיר |
|---|---|---|
| 1. יישוב | `getcities-lang?CityStartsWith=&Lang=he` | `CityID` (שדה `id`) |
| 2. רחוב | `GetStreets-lang?CityID=&SearchMode=ID-StartsWith&StartsWith=&Lang=he` | `StreetID` (שדה `id`) |
| 3. מיקוד | `SearchZip-Lang?CityID=&StreetID=&House=&Lang=he&ByMaanimID=true` | `Result.zip` |
| 3'. ת.ד | `SearchZip-Lang?CityID=&POB=&Lang=he&ByMaanimID=true` | `Result.zip` |

ה-endpoints שהשרת המקומי חושף (פרוקסי): `/api/cities`, `/api/streets`, `/api/zip`, `/api/zip-pob`.

## הערות

- **CORS**: ל-API אין כותרות CORS, לכן דפדפן מ-origin אחר לא יכול לקרוא לו ישירות —
  השרת המקומי פותר זאת בכך שהוא קורא בצד-שרת.
- אפשר להחליף את המפתח דרך משתנה סביבה: `IL_POST_KEY=xxxx npm start`.
- זהו **API פנימי לא מתועד** של דואר ישראל. אין SLA; המבנה/המפתח עלולים להשתנות.
  לשימוש מסחרי בהיקף — מומלץ פתרון רשמי מול דואר ישראל.
