# Ortak Yıldız — Guess Footballer ⚽

**Ortak Yıldız (Guess Footballer)**, ekranda rastgele eşleştirilen iki futbol kulübünde birden forma giymiş oyuncuları **60 saniye** içinde tahmin etmeye dayanan, tarayıcı tabanlı bir Türkçe futbol hafıza oyunudur.

---

## Oyun Özellikleri ve Kurallar

- **Hedef:** Ekranda gösterilen iki kulüpte de oynamış ortak bir futbolcuyu bulmak.
- **Süre ve Puanlama:** Toplam **60 saniye** süre vardır; her doğru tahmin **+10 puan** kazandırır.
- **Otomatik Tamamlama:** Oyuncu ismi yazılırken öneri listesi (`#suggestionsList`) açılarak yazım hatası olmadan seçim yapılmasını sağlar.
- **Görsel ve İşitsel Geri Bildirim:**
  - Arka plan müziği (`bg-music.mp3`), doğru/yanlış cevap ses efektleri (`correct.mp3`, `wrong.mp3`).
  - Yanlış tahminlerde titreme animasyonu (`.shake`), yeni rekor ve kutlamalar için konfeti tuvali (`#confettiCanvas`).
  - Oyuncu adı, anlık skor, rekor takibi ve 3-2-1 başlangıç geri sayımı.
- **Mobil Uyumlu Tasarım:** Koyu tema ve `480px` altı ekranlar için duyarlı (responsive) yerleşim.

---

## Depo Yapısı

| Dosya / Klasör | Açıklama |
| :--- | :--- |
| `index.html` | Karşılama ekranı, oyun alanı, sonuç ekranı, ses oynatıcılar ve konfeti katmanını içeren ana HTML sayfası. |
| `style.css` | Koyu tema renk paleti, `Poppins` tipografi, kart düzeni, öneri listesi, animasyonlar ve mobil stiller. |
| `data.json` | 15 Süper Lig kulübü ve bu kulüplerin en az ikisinde forma giymiş 25 futbolcuyu içeren JSON veri seti. |
| `assets/` | 19 kulüp logosu (`.png`) ve 3 ses dosyası (`bg-music.mp3`, `correct.mp3`, `wrong.mp3`). |

---

## Veri Seti (`data.json`)

- **Takımlar (15):** Galatasaray, Fenerbahçe, Beşiktaş, Trabzonspor, Başakşehir, Bursaspor, Konyaspor, Sivasspor, Antalyaspor, Kasımpaşa, Ankaragücü, Kayserispor, Göztepe, Adana Demirspor, Gençlerbirliği.
- **Oyuncular (25):** Burak Yılmaz, Caner Erkin, Mehmet Topal, Sergen Yalçın, Emre Belözoğlu, Mert Günok, Umut Bulut, Serdar Gürler, Şener Özbayraklı, Tolga Ciğerci, Yusuf Erdoğan, Ozan Tufan, Volkan Şen, Hasan Ali Kaldırım, Aatif Chahechouhe, Salih Uçan, Emre Akbaba, Adem Büyük, Soner Aydoğdu, Serdar Aziz, Tümer Metin, Gökhan Gönül, Egemen Korkmaz, Tolgay Arslan, Jeremain Lens.

Yeni oyuncu veya takım eklemek için `data.json` içindeki `teams` ve `players` dizilerini güncellemeniz ve ilgili kulüp logosunu `assets/` klasörüne yerleştirmeniz yeterlidir.

---

## Yerel Ortamda Çalıştırma

Tarayıcıların güvenlik politikası (CORS) nedeniyle `data.json` dosyası doğrudan `file://` üzerinden okunamayabilir. Projeyi yerel bir HTTP sunucusuyla çalıştırın:

```bash
# Python 3 ile
python -m http.server 8000
```

Ardından tarayıcıdan `http://localhost:8000` adresini açın. (Alternatif olarak VS Code **Live Server** eklentisi kullanılabilir.)

---

## Mevcut Durum ve Bilinen Eksikler

Depo incelemesinde fark edilen ve oyunun tam çalışması için tamamlanması gereken noktalar şunlardır:

- **`app.js` dosyası depoda bulunmamaktadır:** `index.html` 79. satırda `<script src="app.js"></script>` dosyasını çağırmaktadır. `app.js` eklenmeden sayfa açıldığında başlatma butonu `"Veriler Yükleniyor..."` durumunda devre dışı kalacaktır.
- **`assets/placeholder.png` dosyası eksiktir:** `index.html` içinde takım logoları için başlangıç görseli olarak `assets/placeholder.png` tanımlıdır ancak `assets/` klasöründe yer almamaktadır.
- **Kullanılmayan kulüp logoları:** `assets/` klasöründe `barcelona.png`, `realmadrid.png`, `atleticomadrid.png` ve `gaziantep.png` görselleri bulunmaktadır; bu kulüpler henüz `data.json` listesine dahil edilmemiştir.
