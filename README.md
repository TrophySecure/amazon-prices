[Amazon Prices](https://apify.com/genuine_xiphisternum/amazon-prices?fpr=data)

# Amazon Prices Scraper (Python)

Actor يقوم بجمع وتتبع أسعار المنتجات (مثل الموبايلات، اللابتوبات، الأجهزة المنزلية) من:

- Amazon
- Noon
- Souq (جزء من Amazon)

## التشغيل محليًا

1. ثبّت Apify CLI
2. `apify login`
3. `apify run` (سيطلب إدخال input حسب `input_schema.json`)

## مثال Input

```
{
  "product": "iPhone 15",
  "sites": ["amazon", "noon", "souq"],
  "country": "EG"
}
```