# Rayan Khaled

صفحة شخصية لريان خالد، مهندسة برمجيات. موقع ثابت (HTML وCSS وJS في ملف واحد) من غير باك إند.

- `index.html`: الصفحة كاملة
- `shots/`: لقطات واجهات المشاريع
- `netlify.toml`: إعداد النشر على Netlify (من غير build)

## قبل النشر الحقيقي

في أول سكربت داخل `index.html` فيه الكائن `CONTACT`: عبّي الإيميل ورقم الواتساب (بمفتاح الدولة، أرقام بس) وروابط LinkedIn وGitHub وInstagram. اللي يبقى فاضي يظهر للزائر "ينضاف قريباً".

## النشر

1. ارفعي المجلد على GitHub.
2. في Netlify: Add new site ← Import an existing project ← اختاري المستودع ← Deploy. (Build command فاضي، Publish directory: `.`)
