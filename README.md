# Google Flow Fix

[![CI](https://github.com/Alharith380/google-flow-fix/actions/workflows/ci.yml/badge.svg)](https://github.com/Alharith380/google-flow-fix/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

إضافة متصفح (Chrome Extension) تتخطى صفحات إعادة التوجيه التي يعرضها موقع **Google Flow** (`flow.google.com`) عندما يعتبر أن بلدك أو متصفحك غير مدعوم أو أن الخدمة غير متاحة.

A Manifest V3 Chrome extension that skips the client-side redirects Google Flow (`flow.google.com`) uses for unsupported countries, unavailable service and unsupported browsers.

---

## المميزات

- تخطي إعادة التوجيه إلى `/unsupported-country` (البلد غير مدعوم).
- تخطي إعادة التوجيه إلى `/unavailable` (الخدمة غير متاحة).
- تخطي إعادة التوجيه إلى `/unsupported-browser` (المتصفح غير مدعوم).
- تعمل فقط على `https://flow.google.com/*` ولا تلمس أي موقع آخر، ولا تطلب أي صلاحيات إضافية.
- لا تجمع بيانات ولا ترسل أي شيء إلى أي خادم خارجي.
- تظهر بطاقة ترحيب قصيرة عند نجاح التخطي فعلاً.
- إن غيّرت جوجل كود موقعها ولم تعد الأنماط تطابق، تترك الإضافة الصفحة كما هي ولا تكسرها، وتكتب تحذيراً في الـ Console.

## كيف تعمل

يقرأ السكربت (`extension/content-scripts/content.js`) أثناء تحميل الصفحة حزمة JavaScript الرئيسية للتطبيق من `gstatic.com`، ويطبّق عليها ثلاثة أنماط (regex) تعطّل شروط إعادة التوجيه، ثم يعيد تشغيل الحزمة المعدّلة بدلاً من الأصلية. لا يُطبَّق التعديل إلا إذا طابق كل نمط موضعاً واحداً بالضبط، وإلا تُترك الصفحة دون تغيير.

## هيكل المشروع

```
google-flow-fix/
├── README.md
├── LICENSE
└── extension/
    ├── manifest.json            # Manifest V3
    ├── content-scripts/
    │   └── content.js           # منطق التخطي + بطاقة الترحيب
    └── icon/                    # 16 / 32 / 48 / 96 / 128 px
```

## التثبيت

1. حمّل المشروع: **Code ← Download ZIP**، ثم فك الضغط.
2. افتح `chrome://extensions` في Chrome أو Edge أو أي متصفح يعتمد Chromium.
3. فعّل **وضع المطوّر (Developer mode)** من أعلى الصفحة.
4. اضغط **Load unpacked** واختر المجلد **`extension`** (وليس المجلد الرئيسي).
5. افتح [flow.google.com](https://flow.google.com) وحدّث الصفحة.

بعد أي تعديل على الكود: اضغط **Reload** على الإضافة في `chrome://extensions` ثم حدّث الصفحة.

## ملاحظات وقيود

- **التخطي من جهة المتصفح فقط:** الإضافة تعطّل الفحوصات الموجودة في كود الواجهة. إذا كانت القيود مفروضة من **خادم جوجل** (حسب الموقع الجغرافي أو الحساب)، فقد تفتح الواجهة لكن بعض الميزات لن تعمل.
- **قد تتوقف عن العمل:** لأنها تعتمد على أنماط في كود جوجل المضغوط، فأي تحديث لبنية الكود قد يكسرها ويحتاج إلى تحديث الأنماط.
- **التوافق:** متصفحات Chromium (Chrome وEdge وBrave…).

## إخلاء المسؤولية

هذا المشروع **لأغراض تعليمية وتجريبية** فقط. تجاوز قيود المنطقة أو المتصفح قد يخالف **شروط استخدام Google**، والمستخدم وحده المسؤول عن استخدامه. الإضافة غير مرتبطة بشركة Google ولا مدعومة منها.

## المطوّر

**الحارث مياسا (Al-Harith Mayyasa)**

## الترخيص

MIT — انظر [LICENSE](LICENSE).
