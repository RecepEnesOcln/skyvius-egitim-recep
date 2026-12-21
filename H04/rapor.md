## Görev

H03'teki x500 simülasyonunda QGroundControl ile hazırlanan görev: 10 m kalkış, iki waypoint ve Return.

* Görev dosyası: [gorev.plan](gorev.plan)
* Ekran kaydı: Dosyada mevcut

## Görev bilgileri

* Waypoint sayısı: 2
* İrtifa referansı: Relative (Uçağın kalktığı yükseklik 0 olarak kabul edilir.)
* Gözlenen sonuç: Waypoint 2 den 3 e giderken yuvarlak bir dönüş yapıyor drone'un dönüş fiziğine göre. Ayriyeten bu yuvarlağın boyutu bizim araç konfigürasyonumuzdaki NAV\_ACC\_RAD değperimize bağlı varsayılan olarak orası 10 metre bu yüzden waypoint 2 ye 10 metre kala diğer güzergaha olan dönüşü gerçekleştiriyor. Ayriyeten 3. waypointe gelmeden durup 30 m ye kadar yükselip öyle başlangıç noktasına dönüyor bunun sebebi de yine araç konfigürasyonundaki RTL\_RETURN\_ALT ayarı. Bu varsayılan olarak 30 olduğundan dolayı 30m ye kadar çıkıp öyle dönüş yapıyor. Yani aracımız waypoint 3 e 10m kala duruyor (NAV\_ACC\_RAD değeri 10 olduğundan 10m kaldığında varmış sayıyor.) sonra 30m yükseliyor, sonra başlangıç yerine dönüyor. 

## Geofence ve failsafe ayarlarının yeri

* Geofence: Plan / Fence
* Failsafe: Vehicle Configuration / Safety

