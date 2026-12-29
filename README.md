Last updated: 2026-11-27

# مكتبة random للغة APL

كلمات عربية إضافية للغة APL (random).

## التثبيت

```
عمار مكتبة تحميل random
```

أو من داخل مشروعك:

```apl
استورد random
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `عشوائي_كسر` | `random.random` | دالة |
| `عشوائي_عائم` | `random.uniform` | دالة |
| `عشوائي_عدد` | `random.randint` | دالة |
| `عشوائي_خطوة` | `random.randrange` | دالة |
| `عشوائي` | `random.choice` | دالة |
| `عشوائي_أوزان` | `random.choices` | دالة |
| `عشوائي_عينة` | `random.sample` | دالة |
| `خلط` | `random.shuffle` | دالة |
| `عشوائي_طبيعي` | `random.gauss` | دالة |
| `عشوائي_متماثل` | `random.normalvariate` | دالة |
| `عشوائي_لوغ` | `random.lognormvariate` | دالة |
| `عشوائي_أسي` | `random.expovariate` | دالة |
| `عشوائي_فونميس` | `random.vonmisesvariate` | دالة |
| `عشوائي_جاما` | `random.gammavariate` | دالة |
| `عشوائي_بيتا` | `random.betavariate` | دالة |
| `عشوائي_باريتو` | `random.paretovariate` | دالة |
| `عشوائي_ويبول` | `random.weibullvariate` | دالة |
| `بذرة` | `random.seed` | دالة |
| `حالة_عشوائي` | `random.getstate` | دالة |
| `تعيين_حالة` | `random.setstate` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `random_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
