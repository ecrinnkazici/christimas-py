# Noel Ağacı 🎄

Python, NumPy ve Tkinter ile yazılmış, metin karakterlerinden oluşan dönen bir 3B Noel ağacı. Karlı zeminde ağaç alttan yukarı büyür; garlandalar, süsler, ışıklar, yıldız ve hediyeler sırayla belirir.

## Gereksinimler

- Python 3
- NumPy
- Tkinter

```bash
python -m pip install numpy
```

Linux'ta Tkinter ayrıca kurulmalı olabilir (Debian/Ubuntu):

```bash
sudo apt install python3-tk
```

## Çalıştırma

```bash
python christimas.py
```

## Klavye Kontrolleri

| Tuş | İşlev |
|---|---|
| `Space` | Duraklat / devam et |
| `R` | Sahneyi baştan oluştur |
| `Esc` | Çıkış |

## Animasyon Akışı

| Yaklaşık süre (sn) | Sahne |
|---|---|
| 0 – 3,5 | Kar zemini, gövde ve ağaç belirir |
| 3,5 – 6 | Kırmızı ve altın garlandalar sarılır |
| 4 – 7,5 | Süsler, ışıklar ve yıldız eklenir |
| 5,5 – 8 | Hediyeler ve fiyonklar gelir |

Ağaç sürekli döner (bir tur yaklaşık 12,5 saniye) ve kar yağmaya devam eder.

## Kişiselleştirme

Dosyanın başındaki alanları doldurun. Boş bırakılan yazılar görünmez.

```python
BASLIK = "Mutlu Yıllar!"
ALT_YAZI = "- Adınız"
PENCERE_BASLIGI = "Noel Ağacı"
```

Diğer ayarlar:

| Sabit | Açıklama |
|---|---|
| `TREE_H`, `TREE_R` | Ağacın yüksekliği ve genişliği |
| `TIERS` | Ağaçtaki kat sayısı |
| `TILT` | Kameranın bakış eğimi |
| `BAUBLES` | Süs renkleri |
| `GIFTS` | Hediyelerin konumu, boyutu, rengi ve gecikmesi |
| `NSNOW` | Kar tanesi sayısı |

## Pencere Boyutunu Değiştirmek

`W` değeri 5'in, `H` değeri 7'nin katı olmalıdır; aksi halde program hata verir (örneğin `700`, ikisine de uyar). Sahnenin aynı oranda ölçeklenmesi için `FOCAL` içindeki `805` sayısını da yeni yükseklikle değiştirin.

## Sorun Giderme

Animasyon yavaşsa pencereyi küçültün veya `build_scene()` içindeki nokta sayılarını (`n = ...`) azaltın.
