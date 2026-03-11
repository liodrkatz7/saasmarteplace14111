# חיבור Vercel + GitHub (בלי לאבד Git)

## שלב 1: צור ריפו ב-GitHub

1. לך ל-[github.com/new](https://github.com/new)
2. **Repository name:** `saas-marketplace`
3. **אל תסמן** README, .gitignore, או license
4. לחץ **Create repository**

## שלב 2: חבר את ה-remote ודחוף

```powershell
cd "c:\Users\lidor\Desktop\SaaS Market Place\saas-marketplace"

git remote add origin https://github.com/YOUR_USERNAME/saas-marketplace.git
git push -u origin master
```

החלף `YOUR_USERNAME` בשם המשתמש שלך ב-GitHub. אם יצרת את הריפו תחת `seolidorkatz`, השתמש ב:

```powershell
git remote add origin https://github.com/seolidorkatz/saas-marketplace.git
git push -u origin master
```

## שלב 3: חבר Vercel ל-GitHub

1. לך ל-[vercel.com/new](https://vercel.com/new)
2. בחר **Import Git Repository**
3. בחר את `saas-marketplace` (אם מופיע)
4. אם לא מופיע: **Add GitHub Account** → אשר גישה
5. **Root Directory:** השאר ריק (הפרויקט כבר בשורש)
6. **Framework Preset:** Next.js (זיהוי אוטומטי)
7. **Build Command:** `npm run build` (ברירת מחדל)
8. לחץ **Deploy**

## שלב 4: הגדרות אחרי הדיפלוי הראשון

- **Settings → General → Node.js Version:** 18.x או 20.x
- **Settings → Environment Variables:** הוסף `NEXT_PUBLIC_SUPABASE_URL` ו-`NEXT_PUBLIC_SUPABASE_ANON_KEY` אם רוצה חיבור ל-Supabase

---

כל היסטוריית ה-Git נשארת מקומית. ה-push רק מעתיק את ה-commits ל-GitHub.
