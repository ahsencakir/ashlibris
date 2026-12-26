# Ashlibris (Windows Edition)

**Ashlibris**, Windows (x64) ve Android için geliştirilmiş; çevrimdışı öncelikli, reklamsız ve hesap gerektirmeyen **kişisel kütüphane, fiziksel kitaplık düzenleyici, etkileşimli TR/EN e-kitap okuyucu ve SM-2 kelime kartı** uygulamasıdır.

> Bu depo yalnızca derlenmiş **Windows sürümlerinin** (`.exe` kurulum ve `.zip` taşınabilir paket) dağıtımı içindir. Android sürümü Google Play üzerinden dağıtılır.

---

## İndirme (Windows 10/11 x64)

En güncel sürümü [Releases](https://github.com/ahsencakir/ashlibris/releases/latest) sayfasından indirebilirsiniz:

| Paket | Önerilen Kullanım | Açıklama |
|---|---|---|
| **`Ashlibris-Setup.exe`** | **Önerilen (Kurulum)** | Yönetici izni gerektirmez (`%LOCALAPPDATA%\Programs\Ashlibris`), modern Windows klasör seçicisi ve **uygulama içi otomatik güncelleme** desteği içerir. |
| **`Ashlibris-Windows-Portable.zip`** | Taşınabilir (Kurulumsuz) | ZIP'i dilediğiniz klasöre açıp `Ashlibris.exe` dosyasını doğrudan çalıştırabilirsiniz. |

### İlk Çalıştırma (Windows SmartScreen)
Ashlibris bireysel geliştirici tarafından ücretli kod imzalama sertifikası olmadan paketlendiği için Windows ilk çalıştırmada **SmartScreen** uyarısı gösterebilir. Devam etmek için **Ek bilgi → Yine de çalıştır** adımlarını izleyin.

### SHA-256 Doğrulama (v1.0.0)
```text
Ashlibris-Setup.exe:
c49a50a6034fd07e38cdf18ae13dc26ad79deafef2b02d3c638aa5fc19d6222e

Ashlibris-Windows-Portable.zip:
cc5404e158b2a45a40a3fbaf10af6c96fbfd3a698d7798057bedf1acf35f1393
```

---

## Öne Çıkan Özellikler

- **Etkileşimli TR/EN Okuyucu (EPUB, PDF, TXT):** Sayfalı veya kaydırmalı okuma, 147 bin kelimelik gömülü çevrimdışı sözlük, deyim (phrasal verb) eşleştirme, sesli okuma (TTS), renkli vurgular ve notlar.
- **Fiziksel Kitaplık Dolabı:** Gerçek kitaplıklarınızı ahşap dolap görünümünde raflayın; sürükle-bırak raf içi sıralama, konum notu, koleksiyonlar, okuma sırası ve ödünç takibi.
- **Yerel Wi-Fi QR Aktarımı (PC ↔ Android):** Ev Wi-Fi ağında tek kullanımlık 6 haneli kodla telefon ve bilgisayar arasında kitaplarınızı, raflarınızı, kapakları, kelimeleri ve notları bulut sunucu olmadan doğrudan birleştirin.
- **SM-2 Kelime Kartları & Alıntılar Defteri:** Kitaplardan kaydettiğiniz kelimeleri aralıklı tekrarla çalışın; tüm alıntı ve notlarınızı Markdown (`.md`) veya düz metin (`.txt`) olarak dışa aktarın.
- **Çevrimdışı Cümle Çevirisi & Opsiyonel API:** Windows'ta isteğe bağlı indirilebilir yerel ONNX Runtime (Helsinki-NLP OPUS-MT) cümle çevirisi ve dileyenler için kendi Gemini, OpenAI veya DeepL anahtarı desteği.
- **%100 Gizlilik Odaklı:** Reklam yok, analitik yok, hesap yok. Tüm kütüphane verileriniz cihazınızda yerel olarak saklanır.

---

## Bağlantılar

- Tanıtım Sayfası: https://ahsencakir.github.io/xashruu-apps/ashlibris/
- Gizlilik Politikası: https://ahsencakir.github.io/xashruu-policies/ashlibris/
- İletişim: `xashruu.interactive@outlook.com`
