# Çukurova360 — proje notları

## Ne bu?
Çukurova360, üretici firmalara (ilk hedef: Adana/Çukurova tarım makinesi üreticileri) ürünlerini satabilecekleri bayi ve alıcıları, açık devlet destek ve ihalelerini **harita üzerinde** gösteren, firmaya özel bir hizmet sayfasıdır. Her alıcı için alıcının dilinde hazır tanışma mesajı vardır.

Sayfa **firmanın kullanacağı** sayfadır. Proje sahibinin (Bensu) e-posta gönderme ve müşteri takip kısmı bu sayfada YOK; ayrı tutulacak.

İlk müşteri adayı: **Bull Tornado (Tornado Tarım Makineleri)**, Seyhan/Adana — benzinli ve dizel çapa makinesi üreticisi, Türkiye genelinde yeni bayi arıyor. Ücretsiz deneme: 8 Ocak 2027'ye kadar.

## Dosyalar
- `index.html` — Bull Tornado sayfası; tüm sayfa tek dosyada (HTML + CSS + JS). Harici bağımlılık yok, sadece Google Fonts.
- `demirbas/index.html` — Demirbaş Tarım sayfası (aynı tasarım; atomizör, hasat platformu, telli terbiye/dolu filesi). Meyve bölgeleri (Malatya, Isparta, Niğde, Karaman, Antalya, Çukurova) + Gürcistan, Azerbaycan, Irak. Odak: özel alıcılar ve pazar nabzı (Bensu: devlet desteği odaklı görünmesin). Sekmeler: Pazar nabzı (talep sinyalleri SINYAL, rakip fiyatlar FIYAT, satış takvimi TAKVIM, ilan sitelerinde canlı arama ARA, fuarlar FUAR, devlet destekleri en altta) / Özel alıcılar (`o:1`, `ozel` = kişiye özel TR mesaj cümlesi) / Bayiler / Kooperatifler (`k:1`), mesaj dili seçimi (Rusça dahil), mailto/WhatsApp/arama ile tek tıkla gönderme , Excel (CSV) indirme, mesajlarda e-katalog linki ve tarayıcıda saklanan bayi durumu (Yazıldı / Cevap geldi / Görüşme-teklif). Sayfada "ücretsiz" ifadesi geçmez (Bensu istemedi). Sitelerindeki sayaçlar (72 bin vb.) tutarsız olduğu için kullanılmıyor.
- Veri, son `<script>` bloğunun başında:
  - `A` — alıcılar ve bayiler: `ad, ulke, bolge, tur, sehir, ne, marka, tel, mail, kaynak, ll:[boylam,enlem], dil` (dil: tr/ka/en/ar)
  - `F` — firma profili (ad, şehir, fabrika konumu, ürünler)
  - `HIBE` — açık destek programları; `son` = son başvuru (`null` = süresi belirsiz), `poly` = haritadaki bölge. Süresi geçen otomatik gizlenir.
  - `MSG`, `URUN` — tanışma mesajı şablonları ve ürün çevirileri
  - `LAND` — haritanın elle çizilmiş, yaklaşık ülke sınırları
- Haritada birbirine yakın noktalar numaralı kümeye dönüşür; tıklayınca sağ panelde liste açılır.
- Önceki tasarım ("Fırsat Radarı", form + kartlar) git geçmişinde duruyor (commit c47415c).

## Kurallar (değiştirmeden önce oku)
1. **Uydurma veri yok.** Her alıcı ve program gerçek bir kaynaktan gelir ve `kaynak` alanında linki olur. Bulunamayan şey eklenmez.
2. **Tarihi geçen fırsat gösterilmez.** Yeni hibe/ihale eklerken son tarihi `new Date(yıl, ay-1, gün, saat, dk)` ile yaz.
3. **İletişim bilgileri** yalnızca firmaların herkese açık kurumsal bilgileri (site, üretici bayi listesi, rehber). Kişisel telefon/e-posta eklenmez.
4. Firmanın ürününün bir hibeye uyup uymadığı doğrulanmadıysa "uyar" denmez, "kontrol edilmeli" denir.
5. Arayüz dili Türkçe. Yabancı dildeki mesajlar otomatik çeviridir; sayfada bu not korunur.
6. **Büyük değişikliklerden önce sor:** tasarımı baştan kurmak, sayfayı bölmek, veri yapısını değiştirmek gibi işler için önce Bensu'dan onay al.

## Kapsam (Aralık 2026)
- Ülkeler: Türkiye, Gürcistan, Azerbaycan, Irak
- Bayiler: Başak Traktör, Tümosan, New Holland bayileri (Çukurova, Hatay, Gaziantep, Kahramanmaraş, Konya); Tiflis'te 6, Erbil bölgesinde 2 firma

## Sıradaki işler
1. **Veritabanı ve giriş (Supabase):** alıcılar ve fırsatlar veritabanından gelsin; her firmaya şifreli giriş; deneme süresi bitince erişim kapansın; mesaj/cevap takibi. Bensu'nun onayı ve Supabase hesabı gerekli.
2. **Haftalık güncelleme:** Resmi Gazete ilan bölümü, ilan.gov.tr makine alımları, EKAP, UNGM (Irak), etender.gov.az, tenders.procurement.gov.ge ve rda.gov.ge taranır; yeni kayıtlar eklenir.
3. Birden fazla firma için sayfa (her firmaya ayrı profil ve link).
4. Kendi alan adı (ör. cukurova360.com) ve kurumsal e-posta.

## Yayınlama
GitHub Pages: repo ayarlarında Pages → "Deploy from a branch" → `main` / root. Push edilen değişiklik birkaç dakika içinde aynı linkte yayına çıkar.
