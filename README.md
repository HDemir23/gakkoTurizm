# GAKGO TRANSPORT23

GAKGO TRANSPORT23 Uluslararası Taşımacılık İç ve Dış Tic. Ltd. Şti. icin Next.js + React ile hazirlanmis tek sayfalik parallax lojistik landing sayfasi.

Yetkili kisi: Murat Güler

## Komutlar

```bash
npm install
npm run dev
```

Dev server acildiginda sayfa `http://localhost:3000` adresinde calisir.

## Odeme / Bakim Modu

`.env` veya hosting ortam degiskeninde asagidaki degeri kullan:

```bash
PAYMENT_FAILED=false
```

- `true`: Tum sayfalarda bakim ekrani ve HTTP `402 Payment Required`
- `false`: Normal web sitesi
- Degisken tanimsizsa normal web sitesi acilir.

Vercel'de de ayni isimde environment variable tanimlanmali ve deger degistikten
sonra deployment yeniden baslatilmalidir.

## Yapi

- `app/` Next.js app router girisi ve global stiller
- `components/` sayfa bolumleri, header, dil secici ve hero gorsel animasyonu
- `lib/i18n.ts` coklu dil sozlugu ve dil meta verisi
- `hooks/useReveal.ts` scroll reveal davranisi

## Hero Gorseli

Hero kamyon gorseli `public/hero-iveco-truck.png` dosyasindadir. Kendi tır fotografini koymak icin ayni dosyayi degistirmen yeterli.




