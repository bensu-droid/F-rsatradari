# Fırsat Radarı — proje notları

## Ne bu?
Üretici firmaların (ilk hedef: Adana/Çukurova tarım makinesi üreticileri) kendi kullandığı bir demo sayfa.
Firma; adını, şehrini, sektörünü, ürünlerini ve satmak istediği ülkeleri girer. Sayfa ona uyan:
- açık kamu ihalelerini,
- alıcısına makine aldıran destek/hibe programlarını,
- iletişim bilgili özel ve kamu alıcıları (bayi, distribütör, ithalatçı)
gösterir ve firmaya özel bir rapor üretir.

Sayfa **firmanın kullanacağı** sayfadır. Proje sahibinin (Bensu) e-posta gönderme ve müşteri takip kısmı bu sayfada YOK; ayrı tutulacak.

## Dosyalar
- `index.html` — tüm sayfa tek dosyada (HTML + CSS + JS). Harici bağımlılık yok, sadece Google Fonts.
- Veri, `index.html` içindeki son `<script>` bloğunun başındaki dizilerde:
  - `T` — kamu ihaleleri (`tarih` = son teklif/ihale günü, `et` = eşleşme anahtar kelimeleri)
  - `G` — destek/hibe programları (`bas`, `bit`; `bit: null` = süresi belirsiz, devam ediyor)
  - `A` — alıcılar ve bayiler (telefon, e-posta, web, adres, kaynak)
  - `REH` — ülke rehberi metinleri
  - `DEF` — ilk açılıştaki örnek firma ve hazır sektör/ürün listeleri
  - `PROFIL` — firmaya özel bağlantılar (`index.html#tornado` gibi); `bayiArar: true` olan firmada traktör/tarım makinesi satan bayi ve distribütörler "Bayi adayı" olarak öne çıkar
  - `URUN_CEV`, `MSG` — tanışma mesajının ürün çevirileri ve dil şablonları (tr, ka, az, ar)
- Eşleşmede "makine", "ekipman" gibi genel kelimeler (`GENEL`) tek başına sayılmaz.
- Firma bilgileri tarayıcının `localStorage`'ında (`firsat-radari-v2` anahtarı) tutulur; sunucu yok.

## Kurallar (değiştirmeden önce oku)
1. **Uydurma veri yok.** Her ihale, program ve alıcı gerçek bir kaynaktan gelir ve `kaynak` alanında linki olur. Bulunamayan şey eklenmez; gerekirse "kayıt yok" mesajı gösterilir.
2. **Tarihi geçen ilan gösterilmez.** `live()` fonksiyonu bugünden önceki ihaleleri ve bitmiş programları otomatik gizler. Yeni kayıt eklerken tarihleri `D(yıl, ay, gün)` ile yaz.
3. **İletişim bilgileri** yalnızca firmaların herkese açık kurumsal bilgileri (site, rehber). Kişisel telefon/e-posta eklenmez.
4. Örnek firma ("Örnek Tarım Makinaları") temsilidir; gerçek bir firma adıyla örnek yapılmaz.
5. Arayüz dili Türkçe. Yabancı ilanlar Türkçe özetlenir, asıl metin linki korunur.
6. **Büyük değişikliklerden önce sor:** tasarımı baştan kurmak, sayfayı bölmek, veri yapısını değiştirmek gibi işler için önce Bensu'dan onay al.

## Kapsam (Aralık 2026)
- Ülkeler: Türkiye, Gürcistan, Azerbaycan, Irak
- Sektörler: Tarım makineleri, İş ve belediye makineleri, Gıda paketleme (firma kendi sektörünü ekleyebilir)

## Sıradaki işler
- Türkiye'deki özel alıcılar (bayiler, kooperatifler) — kaynaklı iletişim bilgisiyle
- Haftalık güncelleme: Resmi Gazete ilan bölümü, ilan.gov.tr makine alımları, EKAP, UNGM (Irak), etender.gov.az, tenders.procurement.gov.ge ve rda.gov.ge taranıp `T`/`G` güncellenir, süresi geçenler zaten gizlenir
- Gerçek sürümde firma verisinin ortak bir yerde saklanması (şu an sadece tarayıcıda)

## Yayınlama
GitHub Pages: repo ayarlarında Pages → "Deploy from a branch" → `main` / root. `index.html` doğrudan çalışır.
