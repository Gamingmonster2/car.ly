# البنية المعمارية — ARCHITECTURE.md

## الغرض
وصف عالي المستوى لبنية المشروع ليفهم أي وكيل الصورة الكبيرة قبل التعمق.

## نظرة عامة
CARS.COM.LY تطبيق React ثابت الواجهة يتخزّن بيانات السيارات في Firebase Firestore، ويُنشر على GitHub Pages عبر GitHub Actions.

## المكونات الرئيسية
```
src/              → الكود المصدري للتطبيق (React + TypeScript)
public/           → الأصول الثابتة
docs/             → التوثيق (STUDY, GIT-VERSIONS)
firestore.rules   → قواعد أمان قاعدة البيانات
.github/workflows → النشر التلقائي (deploy.yml)
firebase-*.json   → إعدادات Firebase
```

## تدفق البيانات
1. المستخدم يفتح الموقع (GitHub Pages) → تحمّل الواجهة.
2. البيانات تُقرأ وتُكتب في Firebase Firestore وفق `firestore.rules`.
3. عند الدمج إلى `main` → GitHub Actions يبني وينشر تلقائيًا.

## الخدمات الخارجية
- Firebase Firestore (البيانات).
- GitHub Pages (الاستضافة).
- `{{EXTERNAL_SERVICES}}` — حدّثها إن ظهرت خدمات لاحقًا.

## متى تُحدَّث هذه الملفات
- عند إضافة مكوّن رئيسي أو تغيير تدفق البيانات.
- عند تغيير قواعد الأمان في Firestore.
