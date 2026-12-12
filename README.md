# Şafak Kaçmaz

<details>
<summary><strong>Türkçe oku</strong></summary>

Python ile backend sistemleri ve yapay zekâ uygulamaları geliştiren bir bilgisayar mühendisiyim. Projelerimde canlı verilerle çalışıyor, dil modelleri, ses sentezi ve bilgisayarlı görü teknikleri kullanıyorum.

## Seçtiğim projeler

### [AI-ATC](https://github.com/SafakTunqa/AI-ATC) · Uçuş takibi ve telsiz simülasyonu

Django ve WebSocket kullanarak canlı bir uçuş haritası geliştirdim. Telsiz konuşmalarını simüle etmek için bir Celery görevi, Redis’te tutulan uçuş verilerinden [yakındaki uçakları seçiyor](https://github.com/SafakTunqa/AI-ATC/blob/main/core/tasks.py#L156-L186). OpenAI’ın dil modeli bu bilgilere göre bir yanıt yazıyor, uygulama da [yanıtı seslendiriyor](https://github.com/SafakTunqa/AI-ATC/blob/main/core/services/ai_engine.py#L97-L151).

### [WorkspaceMonitor](https://github.com/SafakTunqa/WorkspaceMonitor) · Python ve MQTT ile masa başında etkinlik takibi

Klavyede yazmaya devam eden biri kameranın görüş alanından çıkabilir. Bu yüzden [yüz algılama sonucunu Windows’un ölçtüğü hareketsizlik süresiyle birlikte değerlendiriyorum](https://github.com/SafakTunqa/WorkspaceMonitor/blob/main/collector.py#L325-L351). Sistem, belirlenen süre boyunca hem yüz algılamaz hem de klavye veya fare hareketi görmezse masanın boş olduğunu MQTT üzerinden bildiriyor.

### [VisionBoard](https://github.com/SafakTunqa/VisionBoard) · Tarayıcıda görüntü eşleştirme

Canlı kamera veya ekran görüntüsünde referans görselleri arayan bir Django uygulaması geliştirdim. Kareleri karşılaştırırken arayüzün akıcı kalması için [OpenCV.js’i bir Web Worker içinde çalıştırıyorum](https://github.com/SafakTunqa/VisionBoard/blob/main/static/js/scanner.worker.js#L395-L408).

## Şu sıralar

Çok oyunculu oyunlar da geliştiriyorum. Bir oyun testi başarısız olduğunda, bir dil modeli hata kayıtlarını ve son kod değişikliklerini inceleyerek beni doğru dosyaya yönlendirebilir mi? Şu sıralar bu soruya odaklanıyorum.

---

</details>

I'm a computer engineer working on Python backends and applied AI. My projects combine live data with language models, speech synthesis, and computer vision.

## Selected projects

### [AI-ATC](https://github.com/SafakTunqa/AI-ATC) · Flight tracking and radio simulation

I built a live flight map with Django and WebSockets. To simulate a radio call, a Celery task [selects nearby aircraft](https://github.com/SafakTunqa/AI-ATC/blob/main/core/tasks.py#L156-L186) from flight data cached in Redis. An OpenAI language model uses that context to write a reply, which the app [converts to speech](https://github.com/SafakTunqa/AI-ATC/blob/main/core/services/ai_engine.py#L97-L151).

### [WorkspaceMonitor](https://github.com/SafakTunqa/WorkspaceMonitor) · Event detection with Python and MQTT

A camera can lose sight of someone who is still typing. My collector [combines face detection with Windows idle time](https://github.com/SafakTunqa/WorkspaceMonitor/blob/main/collector.py#L325-L351). It reports an absence over MQTT only when both signals indicate that the desk has been empty for a configurable interval.

### [VisionBoard](https://github.com/SafakTunqa/VisionBoard) · Image matching in the browser

I built a Django app that searches a live camera or screen feed for reference images. A [Web Worker runs OpenCV.js](https://github.com/SafakTunqa/VisionBoard/blob/main/static/js/scanner.worker.js#L395-L408) so the browser can keep the interface responsive while it compares frames.

## Currently exploring

I also build multiplayer games. When a test fails, can a language model use the logs and recent code changes to point me to the right file? That's the question I'm exploring next.
