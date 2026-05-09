

# Lab Report

## Part 1 → 3
- إنشاء مجلدات وملفات (shell_lab, notes, scripts, data).
- تعريف متغيرات البيئة وتعديل الـ PATH والـ prompt.
- إضافة alias وتجربة hello.sh.

## Part 4
- أوامر النصوص (wc, grep, head, tail, tr, cut).
- إنشاء admins.txt و errors.log.

## Part 5
- سكربت greet.sh مع دالة ووسائط.

## Part 6
- إدارة العمليات (sleep, jobs, fg, bg, kill).

## Part 7
- تهيئة Git، إنشاء commit، فرع dev، سجل التعديلات.

## Part 8
- إعداد SSH (مفتاح جديد + agent + عرض المفتاح العام).

---

## Screenshots
(أرفقي صور شاشة تشغيل السكربتات وسجل Git هنا)
![تشغيل السكربت report.sh](screenshot.png)
![سجل Git log](screenshot2.png)
![تشغيل السكربت greet.sh](screenshot3.png)
![صورة إضافية](screenshot4.png)
9---

## Short Answers
1. ما الفرق بين foreground و background؟  
   - الـ foreground بيشغل العملية مباشرة ويحتجز التيرمنال، بينما الـ background بيخليها تشتغل بالخلفية.

2. ليش نستخدم SSH مع Git؟  
   - عشان نعمل اتصال آمن بدون كلمة مرور كل مرة.

---

## report.sh
```bash
#!/bin/bash
echo "Lab Report Summary"
echo "Files in shell_lab:"
ls -la
echo "Git Log:"
git log --oneline
