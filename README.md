# İzole Sızma Testi Laboratuvarı Kurulum ve Doğrulama Raporu

Bu depo, dış ağ/internet erişimine kapalı izole bir sanal laboratuvar ortamının kurulumunu, ağ topolojisini, servis keşiflerini ve doğrulama raporunu içerir.

## Ortam ve Ağ Özeti
* **İzole Sanal Ağ:** VMware Workstation `VMnet1` (Host-Only, `192.168.44.0/24`, DHCP Kapalı, dış ağ erişimi yok)
* **Kali Linux (Saldırgan / Analiz):** `192.168.44.10/24` (`eth0`)
* **Metasploitable 2 (Hedef VM):** `192.168.44.50/24` (`eth0`)
* **Docker DVWA (Hedef Web Uygulaması):** `192.168.44.1:80` (HTTP)

## Yapılan Doğrulamalar
* **İç Ağ Bağlantısı:** Kali Linux üzerinden `192.168.44.50` (`ping`) ve `192.168.44.1` (`curl -I` / `HTTP/1.1 302 Found`) erişimleri doğrulandı.
* **Dış Ağ İzolasyonu:** `ping -c 3 8.8.8.8` testinde dış ağ erişiminin kapalı olduğu (`Ağ erişilebilir durumda değil`) teyit edildi.
* **Servis Keşfi (`Nmap -sV`):** `192.168.44.50` ve `192.168.44.1:80` hedefleri için açık port ve servis sürümleri tarandı.
* **DVWA Kurulumu:** `http://192.168.44.1/setup.php` üzerinden veritabanı oluşturuldu (`Setup successful!`) ve `index.php` arayüzü doğrulandı.

## Depo İçeriği
* `izole-sizma-testi-lab-rapor.pdf`: Kurulum, topoloji, IP planı ve test ekran görüntülerini içeren tam rapor.
* `topoloji.jpeg`: `VMnet1` ağ topolojisi şeması.