# 🌐 Echo-Translate: Global Edition

Bu proje, sesli konuşmaları anlık olarak algılayan, metne çeviren, istenilen dile tercüme eden ve tekrar seslendiren (Speech-to-Speech) modern bir Streamlit uygulamasıdır.

## 🏗️ Proje Yapısı

```text
translator1-main/
├── echo_translate/          # Ana uygulama klasörü
│   ├── app.py               # Streamlit uygulama kodları (Giriş noktası)
│   └── requirements.txt     # Alt klasör için bağımlılıklar
├── requirements.txt         # Ana proje bağımlılıkları (Streamlit Cloud için)
├── packages.txt            # Sistem düzeyi paket bağımlılıkları (apt-get)
└── README.md               # Proje dökümantasyonu (Şu an okuduğunuz dosya)
```

## 🚀 Özellikler

-   **Ses Tanıma (STT):** Google Speech Recognition kullanarak 9 farklı dilde ses algılama.
-   **Akıllı Tercüme:** `deep-translator` kütüphanesi ile daha stabil ve hızlı çeviri altyapısı.
-   **Seslendirme (TTS):** `gTTS` (Google Text-to-Speech) ile tercüme edilen metni doğal sesle seslendirme.
-   **Modern Arayüz:** Streamlit tabanlı, kullanıcı dostu ve interaktif UI.

## 🛠️ Kullanılan Teknolojiler

-   **Python 3.x**
-   **Streamlit:** Web arayüzü.
-   **Deep-Translator:** Çeviri motoru.
-   **gTTS:** Ses sentezleyici.
-   **SpeechRecognition:** Ses işleme.
-   **PyAudio:** Mikrofon erişimi.

## 💻 Kurulum

Projeyi yerel bilgisayarınızda çalıştırmak için:

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/nejdettut/echo_translate2-104-maksim.git
   cd echo_translate2-104-maksim
   ```

2. Gerekli kütüphaneleri yükleyin:
   ```bash
   pip install -r requirements.txt
   ```

3. Uygulamayı başlatın:
   ```bash
   streamlit run echo_translate/app.py
   ```

---
*Geliştirici: [Nejdet TUT](https://github.com/nejdettut)*
