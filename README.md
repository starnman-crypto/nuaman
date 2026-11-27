# Gravur-Studio · استوديو النقش

صفحة باللغة **الألمانية** (`index.html`) للنقش بالليزر الفايبر على المعادن: الزبون يصوّر قطعته، يضيف الاسم أو الشعار أو الزخرفة، يشوف كيف رح يطلع النقش على المعدن، ويرسل الطلب.

النسخة العربية القديمة محفوظة في `ar.html`.

## الجديد بالنسخة الألمانية (خاص بالليزر الفايبر)

- **اختيار المعدن**: Edelstahl، Aluminium eloxiert، Messing/Kupfer، Silber/Gold، Titan، Anderes Metall. كل معدن بيختار تلقائياً طريقة النقش المناسبة إله.
- **تأثيرات الليزر** (بدل الألوان): 
  - Schwarz: نقش أسود (Annealing) على الستانلس والتيتانيوم
  - Tief: حفر عميق (Tiefengravur) للمجوهرات والنحاس
  - Hell: نقش فاتح/فضي على الألمنيوم المؤكسد
  - Gold / Blau: ألوان التلدين (Anlassfarben) على الستانلس والتيتانيوم
  - وتحت كل تأثير شرح قصير بالألماني للزبون.
- **رفع شعار (Logo)**: الخلفية البيضاء أو الشفافة بتنشال تلقائياً، والشعار بياخد شكل النقش.
- **خطوط لاتينية**: Schreibschrift، Handschrift، Klassisch، Antiqua، Modern، Kompakt، Schreibmaschine.
- **قطع تجريبية معدنية**: ستانلس مصقول، ألمنيوم أسود، نحاس أصفر، فضة.
- **نموذج الطلب**: الاسم، الإيميل، الهاتف، المعدن، المقاس، **عدد القطع**، ملاحظات.

إعداد إضافي بالرابط: `&material=steel|alu|brass|silver|titan|other` لتحديد المعدن مسبقاً حسب المنتج.

---

## طريقة النشر

ارفع الملف `index.html` على أي استضافة ثابتة مجانية، مثلاً:

- **GitHub Pages**: من إعدادات المستودع › Pages › اختر الفرع ثم احفظ. يصير الرابط مثل `https://USERNAME.github.io/nuaman/`
- أو Netlify / Vercel / Cloudflare Pages: اسحب الملف وأفلته.

## إعداد الصفحة من الرابط

كل الإعدادات تُضاف في آخر الرابط، بدون تعديل الكود:

| الإعداد | مثال | الوظيفة |
|---|---|---|
| `store` | `?store=Lasergravur Weber` | اسم المتجر في أعلى الصفحة |
| `wa` | `&wa=49170XXXXXXX` | رقم واتساب يستقبل الطلبات (بالصيغة الدولية بدون +، مثلاً 49170…) |
| `endpoint` | `&endpoint=https://...` | رابط يستقبل الطلب كاملاً بصيغة JSON (Zapier, Make, Google Apps Script…) |
| `product` | `&product=Schlüsselanhänger محفورة` | اسم المنتج يظهر في الطلب |
| `sku` | `&sku=KA-01` | رمز المنتج |
| `demo` | `&demo=0` | فتح الصفحة فارغة بدون التصميم التجريبي |

مثال كامل:

```
https://USERNAME.github.io/nuaman/?store=Lasergravur Weber&wa=49170XXXXXXX&product=Schlüsselanhänger&demo=0
```

### كيف يصل الطلب؟

- **عبر واتساب** (`wa`): تُحفظ صورة التصميم على جوال الزبون ويُفتح واتساب برسالة جاهزة فيها الاسم والجوال ونوع القطعة والنص المطلوب. الزبون يرفق الصورة ويرسل. هذه أسهل طريقة للبدء.
- **عبر رابط استقبال** (`endpoint`): يُرسل الطلب كاملاً مع صورة التصميم (JPG بصيغة base64) وبيانات التصميم القابلة لإعادة الفتح.
- **داخل المتجر** (iframe): الصفحة ترسل الطلب لصفحة المتجر الأم عبر `postMessage` (انظر الأسفل).

## الربط مع المتجر

### الطريقة ١: زر أو رابط (تعمل مع كل المنصات)

في وصف المنتج أو في القائمة أضف زراً يفتح الرابط:

```html
<a href="https://USERNAME.github.io/nuaman/?store=Lasergravur Weber&wa=49170XXXXXXX&product=Schlüsselanhänger"
   style="display:inline-block;background:#8c4a24;color:#fff;padding:12px 22px;border-radius:8px;text-decoration:none;font-weight:bold">
  Jetzt Gravur gestalten
</a>
```

### الطريقة ٢: تضمين داخل صفحة في المتجر

في المنصات التي تسمح بكود HTML مخصص (Shopify، WooCommerce/WordPress، وصفحات سلة وزد التي تقبل HTML):

```html
<iframe id="naqsh" src="https://USERNAME.github.io/nuaman/?store=Lasergravur Weber&product=Schlüsselanhänger"
        style="width:100%;height:900px;border:0" allow="camera"></iframe>
<script>
  window.addEventListener('message', function (e) {
    if (!e.data || typeof e.data !== 'object') return;
    // تعديل ارتفاع الإطار تلقائياً
    if (e.data.type === 'nuaman-height') document.getElementById('naqsh').style.height = e.data.height + 'px';
    // استلام الطلب
    if (e.data.type === 'nuaman-design-order') {
      console.log('طلب جديد', e.data.name, e.data.phone, e.data.texts);
      // e.data.image  صورة التصميم (JPG base64)
      // e.data.design بيانات التصميم
      // هنا: أضف المنتج للسلة، أو أرسل البيانات لنظامك
    }
  });
</script>
```

> ملاحظة: إذا متجرك ما بيسمح بسكربتات داخل وصف المنتج (متل كتير من قوالب Etsy وeBay)، استعمل الطريقة ١ (زر برابط) مع واتساب أو `endpoint`.

### محتوى الطلب

```json
{
  "type": "nuaman-design-order",
  "name": "Anna Weber",
  "phone": "+49 170 ...",
  "email": "kunde@example.de",
  "material": "Edelstahl",
  "size": "8 × 5 cm",
  "qty": 2,
  "notes": "Rückseite gravieren",
  "product": "Schlüsselanhänger",
  "sku": "KA-01",
  "texts": [{ "text": "Familie Weber", "font": "Great Vibes", "effect": "Schwarz" }],
  "effects": ["Schwarz"],
  "hasLogo": false,
  "image": "data:image/jpeg;base64,...",
  "design": [ ... ],
  "createdAt": "2026-11-27T20:00:00.000Z"
}
```

## تعديل الشكل

- الألوان في أول ملف `index.html` داخل `:root` (مثل `--accent` للون الأساسي).
- الزخارف في `ORN`، النقشات في `PATS`، الخطوط في `FONTS`، تأثيرات الليزر في `EFFECTS`، والمعادن في `MATERIALS`.
