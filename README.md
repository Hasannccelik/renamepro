# renamepro

renamepro, bir klasördeki ses dosyalarını (mp3, wav, flac, m4a, ogg) interaktif menü üzerinden toplu şekilde yeniden adlandırmayı sağlayan bir komut satırı aracıdır.  
Ayrıca yapılan tüm değişiklikleri geri almayı sağlayan
`--undo` modu içerir.

## Özellikler

- Ortak kelimeyi dosya adlarından tamamen silme
- Ortak kelimeyi başka bir kelime ile değiştirme
- Tüm dosyaları sıralı şekilde numaralandırma
- Ortak kelimeyi dosya adının başına taşıma
- Tüm dosya adlarını temizleyip düz numaralandırma yapma
- Geri alma desteği (`renamepro --undo`)
- Boşluk içeren dosya adları ile sorunsuz çalışma
- Tüm işlemleri tek bir interaktif menü üzerinden yönetme

## Kullanım

Bulunduğun klasörde:

renamepro

css
Copy code

Program bir menü açar ve 1–5 arası seçeneklerden birini seçerek yeniden adlandırma işlemini başlatırsın.

Yapılan tüm değişiklikleri geri almak için:

renamepro --undo

powershell
Copy code

Bu komut, `renamepro_undo.log` dosyasındaki orijinal adlara göre tüm dosyaları eski haline döndürür.

## Kurulum

Linux üzerinde kurulumu:

sudo wget -O /usr/local/bin/renamepro https://raw.githubusercontent.com/<kullanici>/<repo>/main/renamepro
sudo chmod +x /usr/local/bin/renamepro

markdown
Copy code

## Desteklenen Dosya Formatları

- mp3  
- wav  
- flac  
- m4a  
- ogg  

## Geri Alma Mekanizması

renamepro, işlem yapılmadan önce tüm dosyaların eski ve yeni adlarını  
`renamepro_undo.log` dosyasına şu formatta yazar:

eski_ad|yeni_ad

powershell
Copy code

`--undo` komutu çalıştırıldığında bu dosya okunarak tüm dosyalar eski adlarına döndürülür.

## Gereksinimler

Ek bir bağımlılık gerektirmez.  
Varsayılan Linux araçları ile çalışır.

## Lisans

MIT Lisansı altında dağıtılmaktadır.
