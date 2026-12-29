<p align="right"><a href="README.md"><img src="docs/dil/tr-on.svg" height="30" alt="Türkçe"></a> <a href="README.en.md"><img src="docs/dil/en-off.svg" height="30" alt="English"></a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/kapak-dark.svg">
  <img src="docs/kapak-light.svg" alt="OpenCV denemelerim" width="100%">
</picture>

Görüntü işlemeye bu küçük Python denemeleriyle başladım. Hepsi bilgisayarın kamerasıyla çalışır.

```mermaid
flowchart LR
    K[Kamera] --> H[HSV'ye çevir] --> M[Renk maskesi] --> C[Kontur bul] --> S[Sonucu çiz]
```

| Klasör | Ne yapar |
|---|---|
| [`parmaksay`](parmaksay) | Eli kaydırıcıyla seçilen HSV aralığıyla ayırır, konturun çukurlarını sayarak kaç parmağın açık olduğunu bulur |
| [`red-detection`](red-detection) | Kırmızı ve mavi nesneleri HSV aralığıyla bulur, etrafına kutu çizer |
| [`yolov3`](yolov3) | YOLOv3 ayar dosyası ve sınıf adları (ağırlık dosyası depoda yok) |

## Çalıştırmak

```
pip install opencv-python numpy
python parmaksay/main.py
```

Çıkmak için pencere açıkken `q` ya da `Esc` tuşuna bas. Renk aralıkları ışığa göre değişir; nesneyi bulamıyorsa dosyanın başındaki `lower` ve `upper` değerleriyle oyna.

Bu denemelerin devamı: [Hedef Takip](https://github.com/Apof1/HedefTakip)
