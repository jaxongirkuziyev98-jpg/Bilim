# BilimJang

BilimJang — real vaqt rejimidagi ta’limiy bellashuv ilovasi. Loyiha React, TypeScript, Vite, Express va Socket.IO asosida ishlaydi.

## Talablar

- Node.js 20 yoki undan yangi versiya
- npm

## O‘rnatish

```bash
npm install
```

## Ishga tushirish

```bash
npm run dev
```

Ilova odatda `http://localhost:3000` manzilida ochiladi. Server sog‘lomligini tekshirish: `http://localhost:3000/api/health`.

## Production build

```bash
npm run build
```

Builddan keyin serverni production rejimida ishga tushiring:

```bash
# Linux / macOS
NODE_ENV=production npm start

# Windows PowerShell
$env:NODE_ENV="production"; npm start
```

## AI funksiyalari

AI izohlash funksiyalari uchun `.env.example` faylidan `.env` nusxa yarating va `GEMINI_API_KEY` qiymatini o‘zingizning API kalitingiz bilan to‘ldiring. API kalitini hech qachon ommaviy repozitoriyga joylamang. AI kalitisiz ham asosiy o‘yin va xonalar funksiyalaridan foydalanish mumkin.
# Bilim
