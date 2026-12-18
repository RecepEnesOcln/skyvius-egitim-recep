## Karşılaştırma

| Uçuş Modu | Ne iş yapar | İhtiyaç duyduğu konum bilgisi |
|:---:|---|---|
| PX4-Position | Stick'lerle yatay ivme/hız ve dikey tırmanma hızı kontrol edilir; stick'ler bırakıldığında araç frenleyip 3B konumunu ve irtifasını rüzgara karşı sabit tutar. | Geçerli 3B konum tahmini, irtifa ve yönelim bilgisi gerekir. |
| ArduPilot-Loiter | Stick'lerle konum, irtifa ve yön kontrol edilir; stick bırakıldığında araç yavaşlayıp durarak yerini korur. | İyi bir 3D GPS kilidi veya GPS dışı konum sensörü, irtifa ve sağlıklı pusula bilgisi gerekir. |

## Bileşenler

| Bileşen | Sınıfı | Görevi |
|:---:|:---:|---|
| Pixhawk | Donanım | Uçuş Kontrol Kartı. |
| PX4 | Yazılım | Uçuş kontrol kartı üzerinde çalışan Otopilot yazılımı. |
| Jetson | Donanım | Görev Bilgisayarı. |
| ROS 2 | Yazılım | Linux tabanlı bir framework görev bilgisayarında çalışır. |
| QGroundControl | Yazılım | Karadan aracı kontrol edebildiğimiz açık kaynaklı yazılım. |
| MAVLink | Protokol | Pixhawk ile yer istasyonu arasındaki iletişimde kullanılan haberleşme protokolü. |
| MAVSDK | Kütüphane | MAVLink mesajlarını okumak ve göndermek için kullandığımız yüksek seviyeli programlama kütüphanesi. |
| XRCE-DDS | Protokol | Pixhawk ile Jetson arasında haberleşmede kullanılan protokol. |

## Soru

**SORU:** Bir protokol ile programlama kütüphanesi arasındaki farkı bir örnekle anlat.

Protokol yazılımların ve donanımların aralarında konuştukları dildir, kütüphaneler ise bu dilleri bizim daha anlayabileceğimiz şekilde yazmamızı sağlayan hazır kodların olduğu paketlerdir.

## Kaynakça

- [PX4 Position](https://docs.px4.io/main/en/flight_modes_mc/position)
- [ArduPilot Loiter](https://ardupilot.org/copter/docs/loiter-mode.html#loiter-mode)
