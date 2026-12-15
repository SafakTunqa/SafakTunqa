# Şafak Kaçmaz

<details>
<summary><strong>Türkçe oku</strong></summary>

Python ile backend sistemleri ve yapay zekâ uygulamaları geliştiren bir bilgisayar mühendisiyim. Projelerimde canlı verilerle çalışıyor, dil modelleri, ses sentezi ve bilgisayarlı görü teknikleri kullanıyorum. Google Play'de yayına hazırladığım, iki oyunculu ve gerçek zamanlı bir açık artırma oyunu olan BiFazla'yı da ben geliştiriyorum.

## Seçtiğim projeler

### [Playtest AI](https://github.com/SafakTunqa/playtest-ai) · Gerçek zamanlı bir mobil oyunda kanıta dayalı hata tespiti

Mobil ağdaki oyuncular açık artırmanın ortasında bağlantıyı kaybedip geri dönebiliyor. Dönen oyuncu "eski fiyatı gördüm" dediğinde bunu değerlendirmek zor, çünkü fiyat o arada gerçekten yükselmiş olabilir. Playtest AI, Google Cloud'da BiFazla'nın oyun sunucusunun yanında çalışan bir FastAPI ve PostgreSQL servisi. Aynı durum sürümü için [sunucunun gönderdiği teklifi uygulamanın ekrana çizdiği teklifle karşılaştırıyor](https://github.com/SafakTunqa/playtest-ai/blob/3d0b6c137c2b84ec61131d4720d991aa79bc9884/playtest/reconnect.py#L52-L65). Beş bulgu türü, model maliyeti olmadan sade Python kurallarından çıkıyor. Dil modeli incelemesi isteğe bağlı ve bir yanıt ancak [alıntısı ve gösterdiği kanıtlar doğrulanırsa](https://github.com/SafakTunqa/playtest-ai/blob/3d0b6c137c2b84ec61131d4720d991aa79bc9884/playtest/review.py#L131-L136) panelde görünüyor. 30 örneklik ölçümde en güçlü model her seferinde doğru ilk kontrolü seçti. Ancak 10 yanıtı hiç kanıt göstermediği için yalnız 20'si kullanılabilir oldu.

### [AI-ATC](https://github.com/SafakTunqa/AI-ATC) · Uçuş takibi ve telsiz simülasyonu

Django ve WebSocket kullanarak canlı bir uçuş haritası geliştirdim. Telsiz konuşmalarını simüle etmek için bir Celery görevi, Redis’te tutulan uçuş verilerinden [yakındaki uçakları seçiyor](https://github.com/SafakTunqa/AI-ATC/blob/main/core/tasks.py#L156-L186). OpenAI’ın dil modeli bu bilgilere göre bir yanıt yazıyor, uygulama da [yanıtı seslendiriyor](https://github.com/SafakTunqa/AI-ATC/blob/main/core/services/ai_engine.py#L97-L151).

### [WorkspaceMonitor](https://github.com/SafakTunqa/WorkspaceMonitor) · Python ve MQTT ile masa başında etkinlik takibi

Klavyede yazmaya devam eden biri kameranın görüş alanından çıkabilir. Bu yüzden [yüz algılama sonucunu Windows’un ölçtüğü hareketsizlik süresiyle birlikte değerlendiriyorum](https://github.com/SafakTunqa/WorkspaceMonitor/blob/main/collector.py#L325-L351). Sistem, belirlenen süre boyunca hem yüz algılamaz hem de klavye veya fare hareketi görmezse masanın boş olduğunu MQTT üzerinden bildiriyor.

### [VisionBoard](https://github.com/SafakTunqa/VisionBoard) · Tarayıcıda görüntü eşleştirme

Canlı kamera veya ekran görüntüsünde referans görselleri arayan bir Django uygulaması geliştirdim. Kareleri karşılaştırırken arayüzün akıcı kalması için [OpenCV.js’i bir Web Worker içinde çalıştırıyorum](https://github.com/SafakTunqa/VisionBoard/blob/main/static/js/scanner.worker.js#L395-L408).

## Şu sıralar

Playtest AI için sırada iki adım var. İlki, gerçek iki telefonda oynanan bir açık artırmayla fiyat kontrolünü canlı ortamda doğrulamak. İkincisi, model incelemesini geliştirme sırasında hiç görülmemiş, bağımsız olarak etiketlenmiş örneklerle ölçmek. Bunun yanında yakın bir soru üzerinde çalışmaya devam ediyorum: Bir oyun testi başarısız olduğunda, bir dil modeli hata kayıtlarını ve son kod değişikliklerini inceleyerek beni doğru dosyaya yönlendirebilir mi?

---

</details>

I'm a computer engineer working on Python backends and applied AI. My projects combine live data with language models, speech synthesis, and computer vision. I also build BiFazla, a real-time two-player auction game that I'm preparing for release on Google Play.

## Selected projects

### [Playtest AI](https://github.com/SafakTunqa/playtest-ai) · Evidence-first QA for a real-time mobile game

Players on mobile networks drop out in the middle of an auction and come back. When they say "I saw the old price", that is hard to judge, because the price may really have risen while they were away. Playtest AI is a FastAPI and PostgreSQL service that runs on Google Cloud next to the BiFazla game server. For the same state revision, it [compares the bid the server sent with the bid the app drew](https://github.com/SafakTunqa/playtest-ai/blob/3d0b6c137c2b84ec61131d4720d991aa79bc9884/playtest/reconnect.py#L52-L65). Its five finding types come from plain Python rules at zero model cost. An LLM review is optional, and an answer is shown only if [its quote and cited evidence check out](https://github.com/SafakTunqa/playtest-ai/blob/3d0b6c137c2b84ec61131d4720d991aa79bc9884/playtest/review.py#L131-L136). In a 30-case evaluation the strongest model chose the right first check every time, but 10 of its answers cited no evidence, so only 20 were usable.

### [AI-ATC](https://github.com/SafakTunqa/AI-ATC) · Flight tracking and radio simulation

I built a live flight map with Django and WebSockets. To simulate a radio call, a Celery task [selects nearby aircraft](https://github.com/SafakTunqa/AI-ATC/blob/main/core/tasks.py#L156-L186) from flight data cached in Redis. An OpenAI language model uses that context to write a reply, which the app [converts to speech](https://github.com/SafakTunqa/AI-ATC/blob/main/core/services/ai_engine.py#L97-L151).

### [WorkspaceMonitor](https://github.com/SafakTunqa/WorkspaceMonitor) · Event detection with Python and MQTT

A camera can lose sight of someone who is still typing. My collector [combines face detection with Windows idle time](https://github.com/SafakTunqa/WorkspaceMonitor/blob/main/collector.py#L325-L351). It reports an absence over MQTT only when both signals indicate that the desk has been empty for a configurable interval.

### [VisionBoard](https://github.com/SafakTunqa/VisionBoard) · Image matching in the browser

I built a Django app that searches a live camera or screen feed for reference images. A [Web Worker runs OpenCV.js](https://github.com/SafakTunqa/VisionBoard/blob/main/static/js/scanner.worker.js#L395-L408) so the browser can keep the interface responsive while it compares frames.

## Currently exploring

Two steps come next for Playtest AI. The first is confirming the price check in production with one auction played on two real phones. The second is measuring the model review on an independent labelled set that was never seen during development. Alongside that, I keep exploring a related question: when a game test fails, can a language model use the logs and recent code changes to point me to the right file?
