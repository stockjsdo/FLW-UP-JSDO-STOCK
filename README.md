# FLW-UP-JSDO-STOCK

نظام متابعة مخزون المستودع وصرف المواد (نموذج رقم 7).

- `index.html`: الموقع (المخزون والصرف، لوحة المتابعة، سندات الصرف).
- `template.docx`: نموذج طلب صرف مواد، يتعبّى تلقائيًا مع كل سند.
- `insp.docx`: محضر الفحص والمعاينة (نموذج 6)، يطلع مع مذكرة الاستلام للأصناف المستديمة.
- `items.json`: بنود جرد 22 ديسمبر 2026م، تُستورد مرة وحدة من داخل الموقع.
- `firebase-config.js`: إعدادات مشروع Firebase.
- `firestore.rules`: قواعد الحماية، تُنسخ في Firestore ← Rules.

البيانات (الكميات والسندات) محفوظة في Firebase Firestore، والدخول بالإيميل وكلمة المرور من Firebase Authentication.

رابط الموقع: https://stockjsdo.github.io/FLW-UP-JSDO-STOCK/
