## Kurulum günlüğü

- Yöntem: WSL2
- Ubuntu sürümü: 22.04
- PX4 sürümü: v1.18.0
- Gazebo sürümü: Gazebo Harmonic (gz sim 8.16.0)

## Başlatma komutu

PX4 SITL ile Gazebo'da x500 ortamını açmak için:

```bash
cd ~/PX4-Autopilot
make px4_sitl gz_x500
```

## Soru

**SORU:** Bu düzende Gazebo ile PX4'ün işi nasıl ayrılıyor?

Gazebo sanal bir dünyadır burada fizik kuralları simüle edilir ve buna göre yer çekimi gps sensörleri vs. gibi sensör verileri üretilir. PX4 ise gerçek uçuş kontrol kartlarındaki yazılımdır. Bu verileri okur ve aracı nasıl uçuracağına karar verir ardından bunu yine gazeboya sanal dünyaya gönderir.
