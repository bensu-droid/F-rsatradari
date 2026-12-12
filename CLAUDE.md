# Çukurova360 — proje notları

## Ne bu?
Çukurova360, üretici firmalara (ilk hedef: Adana/Çukurova tarım makinesi üreticileri) ürünlerini satabilecekleri bayi ve alıcıları, açık devlet destek ve ihalelerini **harita üzerinde** gösteren, firmaya özel bir hizmet sayfasıdır. Her alıcı için alıcının dilinde hazır tanışma mesajı vardır.

Sayfa **firmanın kullanacağı** sayfadır. Proje sahibinin (Bensu) e-posta gönderme ve müşteri takip kısmı bu sayfada YOK; ayrı tutulacak.

İlk müşteri adayı: **Bull Tornado (Tornado Tarım Makineleri)**, Seyhan/Adana — benzinli ve dizel çapa makinesi üreticisi, Türkiye genelinde yeni bayi arıyor. Ücretsiz deneme: 8 Ocak 2027'ye kadar.

## Dosyalar
- `index.html` — Bull Tornado sayfası (Aralık 2026'da Demirbaş şablonuyla yeniden kuruldu; Bensu onayladı). Tek dosya (HTML + CSS + JS), sadece Google Fonts. Üretim betiği: Demirbaş sayfasından türetildi; bundan sonra doğrudan HTML düzenlenir. Sekmeler: Distribütörler (`o:1`; Irak, Azerbaycan, Özbekistan, Romanya) / Bayiler (eski 31 bayi) / Kooperatifler (TARDİP illeri Adana ve Malatya, 7 kayıt) / Görüşmeler / Dünya pazarı (WITS 8432.29 ihracat verisine göre 12 ülke). Ürün grubu seçici: `URK` = hepsi / benzinli / dizel (`URUNP`, `URUND`). Harita sınırları dışında kalan kayıtlar (Özbekistan, Romanya) haritada çizilmez, listede görünür. localStorage anahtarları `c360-tornado-durum`, `c360-tornado-gorusme`. Üstte "Ücretsiz deneme: 8 Ocak 2027'ye kadar" yazısı kalıyor (Bensu istedi; Demirbaş'ta ücretsiz yazmaz). Katalog: tornadomakine.com/download/katalog-2025.pdf (yalnız Türkçe).
- `demirbas/index.html` — Demirbaş Tarım sayfası (aynı tasarım; atomizör, hasat platformu, telli terbiye/dolu filesi). Meyve bölgeleri (Malatya, Isparta, Niğde, Karaman, Antalya, Çukurova) + Gürcistan, Azerbaycan, Irak. Odak: özel alıcılar. "Pazar nabzı" sekmesi Bensu istemediği için kaldırıldı (kod NABIZ fonksiyonunda duruyor, kullanılmıyor) (Bensu: devlet desteği odaklı görünmesin). Sıcaklık puanı PUAN(a): sin (0 yok / 1 yatırım haberi / 2 2026 yatırım-büyüme haberi), uy (ürün uyumu 0-2), ulaşılabilirlik, Türkiye, TARDİP; NEDEN(a) gerekçe metni. Sağ panel 'Önce bunları arayın' = en yüksek puanlı 5 kayıt. 'Yeni' etiketi: eklendi === GUNCEL (her güncellemede GUNCEL değiştirilir). Özel alıcılarda `alici:1` = son kullanıcı (MSGB mesajı), iletişimi yoksa 'Şirketi bul' (Google) düğmesi. Sekmeler: Özel alıcılar (açılış) (`o:1`, `ozel` = kişiye özel TR mesaj cümlesi) / Bayiler / Kooperatifler (`k:1`), mesaj dili seçimi (Rusça dahil), mailto/WhatsApp/arama ile tek tıkla gönderme , Excel (CSV) indirme, mesajlarda e-katalog linki ve tarayıcıda saklanan bayi durumu (Yazıldı / Cevap geldi / Görüşme-teklif). Sayfada "ücretsiz" ifadesi geçmez (Bensu istemedi). Aralık 2026 eklemeleri: üstte **Ürün grubu** seçici (`URK`: hepsi / makine / bahce; her kayıtta `kat:["makine","bahce"]`; bayiler yalnız makine; mesajdaki ürün metni `U(dl)` ile gruba göre değişir: `URUNM`, `URUNB`). Haritadaki filtrelerin yanında **arama kutusu** (`QQ`, `gor(a)`). **Görüşmeler** sekmesi: mesaj penceresinde 'Görüşme ekle' (tarih, kanal, sonuç, kişi, not) → localStorage `c360-demirbas-gorusme` (`LOG`), Excel indirme `gindir()`. **Dünya pazarı** sekmesi: `PAZAR` dizisi (ülke, potansiyel 1-5 = bizim değerlendirmemiz, gerekçe, kaynak linkleri, risk) + listemizdeki kayıt sayısı. Sitelerindeki sayaçlar (72 bin vb.) tutarsız olduğu için kullanılmıyor.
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
