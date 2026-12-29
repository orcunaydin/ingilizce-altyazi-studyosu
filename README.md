# İngilizce Altyazı Stüdyosu

Film ve dizi `.srt` altyazı dosyaları üzerinden **giriş gerektirmeden**, **çevrimiçi/çevrimdışı hibrit çeviri ve seslendirme** ile İngilizce çalışmak için geliştirilmiş hafif, gizlilik odaklı web uygulaması.

## Öne Çıkan Özellikler

- **Hibrit Çeviri (Online → Offline):** Kelime veya çok kelimeli kalıplara tıklandığında önce ücretsiz Google Çeviri uç noktasından anlık Türkçe karşılık çeker. İnternet yoksa veya erişim engellenirse otomatik olarak yerel sözlüğe düşer.
- **IndexedDB Büyük Sözlük Mimarisi:** Standart 5 MB `localStorage` sınırına takılmaz. **30.000–45.000 kelimelik**, tür etiketli (`i.`, `f.`, `s.`) ve örnek cümleli kapsamlı JSON sözlük dosyalarını bile tarayıcıda kalıcı olarak saklar.
- **Tek Buton Akıllı Seslendirme:** İnternet varken Google Çeviri seslendirmesini oynatır; bağlantı yoksa veya hata verirse sessizce tarayıcı içi (`speechSynthesis`) İngilizce seslendirmeye geçer.
- **Akıllı `.srt` İşleme:** Zaman damgalarını ve HTML etiketlerini temizler, devam eden cümle satırlarını birleştirir ve havuzdaki kelimelerin yanında parantez içinde Türkçe anlam gösterebilir.
- **Toplu Çeviri & TXT Dışa Aktarım:** Çoklu ifadeleri tek seferde çevirip havuza ekler; çalışma havuzunu `İngilizce - Türkçe anlam - "Türkçe okunuş"` formatında `.txt` olarak indirir.
- **Girişsiz & USB Uyumlu:** Google hesabı girişi, API anahtarı veya harici veritabanı gerektirmez. Düşük donanımlı bilgisayarlarda ve USB bellek üzerinden yerel olarak çalışır.

## Dosya Yapısı

- `index.html` — Projenin tanıtım ve giriş sayfası
- `studyo.html` — Ana İngilizce altyazı çalışma stüdyosu
- `sozluk.json` *(isteğe bağlı)* — Aynı klasöre eklendiğinde otomatik algılanıp **IndexedDB**'ye yüklenen harici geniş sözlük dosyası
- `README.md` — Proje dokümantasyonu

### `sozluk.json` Formatı

```json
{
  "run": "(f.) koşmak, çalıştırmak; (i.) koşu | Ör: He runs every morning. (O her sabah koşar.)",
  "figure out": "(f.ö.) çözmek, anlamak"
}