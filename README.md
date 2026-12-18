# ⚡ KODU — Tek Dosyalık, Kotasız Kod & AI Asistanı

**KODU**, sunucu masrafı, CPU/GPU kotası veya tarayıcıya model indirme beklemesi olmadan çalışan, tek bir `index.html` dosyasıyla **GitHub Pages** üzerinde barındırılabilen modern bir web arayüzüdür. Varsayılan olarak sunucu taraflı gizli bir anahtar gerektirmez; kullanıcı kendi **Google Gemini**, **ChatGPT (OpenAI)**, **Claude (Anthropic)** veya **DeepSeek** API anahtarını arayüzden ekleyerek doğrudan ilgili sağlayıcıyla görüşür.

---

## ✨ Öne Çıkan Özellikler

* **Sıfır Sunucu & Sıfır Kota:** Statik HTML/CSS/JS mimarisi sayesinde Hugging Face Space CPU Basic kotası veya Docker/VPS maliyeti yoktur.
* **Çoklu Sağlayıcı Desteği:**
  * **Google Gemini** (`gemini-3.5-flash-lite` varsayılan)
  * **ChatGPT / OpenAI** (`gpt-4o-mini` varsayılan)
  * **Claude / Anthropic** (`claude-3-5-haiku-latest` varsayılan)
  * **DeepSeek** (`deepseek-chat` varsayılan)
* **Fiyakalı Koyu Arayüz:** Glassmorphism üst bar, durum göstergesi, hazır prompt çipleri ve açılır/kapanır **Ayarlar & API** modalı.
* **Kod Blokları & Tek Tık Kopyalama:** Yanıtlardaki ```` ```...``` ```` blokları ayrı kartlara ayrılır; hem tüm yanıtı hem de her kod bloğunu tek tıkla kopyalayabilirsin.
* **Esnek Anahtar Saklama:** API anahtarını istersen `localStorage` üzerinden yalnızca kendi tarayıcında hatırlatabilir, istersen tek tıkla temizleyebilirsin.
* **Klavye Kısayolları:** `Enter` ile gönder, `Shift + Enter` ile alt satıra geç.

---

## 📁 Repo Yapısı

```text
kodu/
├── index.html   # Tüm arayüz, stil, Markdown/kod ayrıştırıcı ve API istemcisi
└── README.md    # Dokümantasyon
