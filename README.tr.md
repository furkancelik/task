# task

[English](README.md) · **Türkçe**

2019 Mayıs'ında bir öğleden sonra React ve styled-components ile yazılmış, tek ve durağan bir mobil ekran.

> **Durum:** Arşivlendi. 2019 tarihli prototip; kayıt için duruyor, artık geliştirilmiyor.

Bir iş görüşmesi için hazırlanmış kısa bir arayüz göreviydi: beklenen kazanç bannerı, gün kutuları ve sabah listesindeki kişilerle
adreslerinden oluşan telefon boyutunda tek bir sayfa; küçük styled component'lerle kuruldu.
Bütün veri koda sabit yazılmış, butonların bir işlevi yok.

## Özellikler
- Menü ve sohbet ikon butonlu üst bar (Font Awesome).
- Arka plan görselli, beklenen kazanç tutarını gösteren banner.
- Beş gün kutusu (pazartesi-cuma); ilki "TODAY" olarak vurgulu.
- "MORNING (7AM - 12PM)" bölümünde altı satır: avatar, ad, adres ve harita işareti butonu.

## Kullanılan teknolojiler
- React 16.8, Create React App (react-scripts 3.0.1)
- styled-components 4.2 (`DateBoxItem`'da renkler `active` prop'una göre değişiyor)
- Font Awesome 5 (`@fortawesome/react-fontawesome`), Google Fonts'tan Roboto

## Proje yapısı
```text
src/
├── App.js                # sayfa düzeni ve beş gün kutusu
├── index.js
└── components/
    ├── Header.js         # menü ve sohbet butonları
    ├── Slide.js          # arka plan görselli banner
    ├── DateBoxItem.js    # tek gün kutusu, `active` prop'una göre stillenir
    ├── Content.js        # sabit satırlarıyla "Morning" bölümü
    └── UserItem.js       # avatar, ad, adres, harita butonu
public/images/            # banner arka planı ve avatar görselleri
```

## Yerelde çalıştırma
```bash
yarn install    # ya da npm install
yarn start      # http://localhost:3000
yarn build
```

> 2019'da Create React App 3 ve React 16.8 için yazıldı; güncel sürümlerde çalışması için büyük ihtimalle güncelleme gerekir.

## İlgili projeler
- [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) — 2019'un ilerleyen aylarında başladığım React yönetim paneli
