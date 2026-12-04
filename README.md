# MedVocab — Tibbiy Ingliz Tili (300 Asosiy So‘z)

`medical_english_300_vocabulary.pdf` asosida o‘zbek tilida so‘zlashuvchi tibbiyot talabalari va mutaxassislari uchun yaratilgan interaktiv lug‘at o‘rganish platformasi.

## Asosiy imkoniyatlar

- **To‘liq 300 ta so‘z va 8 ta bo‘lim**: PDF manbadagi asl tartib, raqamlash va o‘zbekcha tarjimalar (`src/data/vocabulary.ts`).
- **8 bosqichli o‘quv tizimi**: 1-bosqichdan boshlab, har bir bosqich yakuniy imtihonidan kamida **80%** ball to‘plab keyingi bosqichni ochish + istalgan kategoriyani erkin ko‘rib chiqish imkoniyati.
- **Kunlik o‘quv oqimi**: `10 / 15 / 20 / 30` ta so‘zlik kunlik maqsad bilan 5 qadamli mashg‘ulot (tanishuv → eslab ko‘rish → qisqa test → qiyin so‘zlar → xulosa).
- **Fleshkartalar**: 3D aylantirish animatsiyasi, klaviatura yorliqlari, EN↔UZ yo‘nalishi, aralashtirish, Web Speech API talaffuz tugmasi va *Bilaman / Qayta o‘rganaman / Qiyin so‘z* baholashi.
- **8 ta faol eslash va test rejimi**:
  - Ko‘p tanlovli test (`EN → UZ`)
  - Teskari test (`UZ → EN`)
  - Javobni yozish (apostrof va katta-kichik harf normalizatsiyasi bilan)
  - 60 soniyalik tezkor sinov
  - Juftliklarni moslash o‘yini
  - Oraliq takrorlash (Spaced Repetition — SRS)
  - Aralash takrorlash (ochilgan bosqichlar va erkin barcha 300 so‘z rejimi)
  - Bosqich yakuniy imtihoni (`>= 80%` o‘tish chegarasi)
- **So‘zlar kutubxonasi**: Jonli qidiruv, bosqich va holat filtrlari, saralash, sevimlilar, batafsil ko‘rish oynasi va tanlangan guruhni takrorlash.
- **Ma’lumotlar saqlanishi**: Barcha natijalar `localStorage` (`medvocab_uz_state_v1`) da saqlanadi, JSON eksport/import va tasdiqlangan nolga tushirish funksiyalari mavjud.

## Ishga tushirish

```bash
cd medvocab
npm install
npm run dev
```

## Tekshirish va yig‘ish (Build & Test)

```bash
npm run typecheck
npm test
npm run build
```
