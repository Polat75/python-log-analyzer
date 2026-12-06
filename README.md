# Python Log Analyzer

SOC analisti eğitimi sırasında yazdığım Python script'leri ve öğrenme günlüğüm.

## Dosyalar
- `hello.py`: Python'da yazdığım ilk program. Ekrana mesaj yazdırır.
- `gun2.py`: Kali Linux ağ bilgilerini (IP, gateway, DNS portu) değişkenlerde tutar ve ekrana yazdırır.

Çalıştırma:
```
python3 gun2.py
```

## Gün 1: Ortam kurulumu
- VirtualBox ve Kali Linux kurdum, snapshot aldım.
- Sistemi güncelledim ve git kurdum.
- İlk Python programımı yazdım.
- TryHackMe ve GitHub hesaplarımı açtım.

Komutlar:
- `whoami`: kullanıcı adını gösterir
- `pwd`: bulunduğum klasörü gösterir
- `ls`: dosyaları listeler
- `python3 --version`: Python sürümünü gösterir
- `passwd`: şifre değiştirir
- `sudo apt update`: paket listesini yeniler
- `sudo apt full-upgrade -y`: sistemi günceller
- `sudo apt install git -y`: git kurar

## Gün 2: Ağ temelleri ve ilk Python
- IP adresi, gateway, DNS ve port kavramlarını öğrendim.
- Bağlantı sorunu olunca önce gateway, sonra internet, sonra DNS test edilir.
- Python'da sayı ile metin farkını öğrendim (`53` sayı, `"53"` metin).

Komutlar:
- `ip a`: IP ve MAC adresini gösterir
- `ip route`: gateway'i gösterir
- `ping -c 4 adres`: bağlantı testi
- `nslookup alanadi`: DNS sorgusu
- `cd`: klasöre girer
- `cat dosya`: dosya içeriğini gösterir
- `nano dosya`: dosya düzenler
- `mv eski yeni`: dosya adını değiştirir
- `python3 dosya.py`: Python dosyasını çalıştırır

Ağ bilgilerim (sanal makine):
- Kali IP: 10.0.2.15
- Gateway: 10.0.2.2
- DNS portu: 53
