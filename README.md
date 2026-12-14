# Farrux

## 1. Project haqida
**Farrux** (`farruxjon0987-ai/Farrux`) — brauzerda `"Hammaga salom"` salomlashuv sarlavhasini ko‘rsatuvchi minimal statik veb-loyiha. Loyiha hech qanday tashqi kutubxona yoki backend qismisiz, oddiy HTML5 sahifa sifatida ishlaydi.

- **Repository manzili:** https://github.com/farruxjon0987-ai/Farrux
- **Asosiy branch:** `main`

## 2. Texnologiyalar
Loyihada faqat standart veb-texnologiyalar ishlatilgan:
- **HTML5** — sahifa tuzilishi va semantik belgilash uchun (`<!DOCTYPE html>`, `<main>`, `<h1>`).
- **UTF-8** — o‘zbekcha matn va maxsus belgilarni to‘g‘ri kodlash uchun (`<meta charset="UTF-8">`).
- **Viewport va SEO Meta teglari** — turli ekran o‘lchamlariga moslashish (`viewport`) va sahifa tavsifi (`description`) uchun.

## 3. Papkalar strukturasi
```text
Farrux/
├── index.html    # Asosiy HTML5 sahifa
└── README.md     # Loyiha texnik hujjati
```

## 4. Loyihani ishga tushirish
Loyiha statik HTML fayldan iborat bo‘lgani uchun o‘rnatish yoki yig‘ish (build) bosqichlari talab qilinmaydi.

1. Repositoryni yuklab oling:
   ```bash
   git clone https://github.com/farruxjon0987-ai/Farrux.git
   ```
2. Loyiha papkasiga kiring:
   ```bash
   cd Farrux
   ```
3. `index.html` faylini istalgan veb-brauzerda (Chrome, Edge, Firefox va b.) oching.

## 5. Asosiy funksiyalar
`index.html` fayli quyidagi asosiy vazifalarni bajaradi:
- **Salomlashuv sahifasini ko‘rsatish:** `<main>` ichidagi `<h1>Hammaga salom</h1>` elementi orqali ekranga asosiy sarlavhani chiqaradi.
- **Til va kodlashni belgilash:** `<html lang="uz">` va `<meta charset="UTF-8">` orqali matnni to‘g‘ri ko‘rsatishni ta’minlaydi.
- **Brauzer sarlavhasi va tavsif:** `<title>Farrux</title>` hamda `<meta name="description">` orqali sahifa nomini va qisqa tavsifini belgilaydi.
- **Moslashuvchan ko‘rinish:** `viewport` meta tegi yordamida sahifani mobil va kompyuter ekranlariga moslashtiradi.
