# Gravur-Studio · Premium Gravur

أداة تصميم بالألماني لـ premiumgravur.de: الزبون بيصوّر قطعته، بيحط عليها نص أو رسمة أو شعار، بيشوف السعر، وبيبعت الطلب.

النسخة العربية القديمة موجودة بملف `ar.html`.

## ٣ خطوات بس

1. **Foto:** تصوير أو رفع صورة، أو تجربة على مثال (ولاعة، سكين، تعليقة، ساعة)، واختيار سطح القطعة (ستانلس/كروم، مدهون، نحاس، فضة/ذهب).
2. **Gestalten:** نص بـ٥ خطوط، ٨ رسومات (قلب، لانهاية، خواتم، كفّ حيوان، شجرة الحياة، نجمة، إطارين)، ورفع شعار أو صورة. لما تختار عنصر بتختار تأثير الليزر: Schwarz أو Tief أو Hell.
3. **Anfrage:** السعر بيبيّن مباشرة حسب لائحة أسعاركم (١٠ يورو للنص أو الرسمة، ١٠–١٥ يورو للصورة الخاصة، +٥ يورو للوجه الخلفي)، والنموذج متل نموذجكم: الاسم، الإيميل، الهاتف، القطعة، الوجه الخلفي، رسالة، Partnercode. وتحته خطوات الشغل اللي بعد الطلب.

## شو انشال

الرسم الحر، النقشات المتكررة، تعديل ألوان الصورة، أزرار الترتيب والعكس، التدوير بزر لحالو، ألوان التلدين، والزخارف الإسلامية.

## إعدادات الرابط

| الإعداد | مثال | الوظيفة |
|---|---|---|
| `wa` | `?wa=49170XXXXXXX` | رقم واتساب يستقبل الطلبات |
| `mail` | `&mail=info@premiumgravur.de` | إيميل يستقبل الطلبات إذا ما في واتساب |
| `endpoint` | `&endpoint=https://...` | رابط بيستقبل الطلب كامل بصيغة JSON |
| `item` | `&item=knife` | المثال اللي بيبيّن أول ما تفتح الصفحة: `lighter` / `knife` / `tag` / `watch` |
| `store` | `&store=Premium Gravur` | الاسم اللي فوق |
| `demo` | `&demo=0` | فتح الصفحة فاضية بدون مثال |

## ربطها بموقعكم (Odoo)

موقعكم مبني على Odoo. أسهل طريقتين:

- **زر:** بصفحة `/dienstleistungen`، خلّي زر «Gravur-Studio» يفتح رابط الأداة.
- **تضمين:** بمحرر Odoo، اسحب بلوك **Embed Code** لمكان قسم Gravur-Studio، وحط فيه:

```html
<iframe id="studio" src="https://USERNAME.github.io/nuaman/?wa=49170XXXXXXX&demo=0"
        style="width:100%;height:900px;border:0"></iframe>
```

## طريقة النشر

ارفع الملف `index.html` على أي استضافة ثابتة مجانية، مثلاً:

- **GitHub Pages**: من إعدادات المستودع › Pages › اختر الفرع ثم احفظ. يصير الرابط مثل `https://USERNAME.github.io/nuaman/`
- أو Netlify / Vercel / Cloudflare Pages: اسحب الملف وأفلته.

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
