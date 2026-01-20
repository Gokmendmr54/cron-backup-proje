# Linux Tabanlı Otomatik Dosya Yedekleme Sistemi

Bu proje, Linux işletim sistemlerinde kullanılan zamanlanmış görev
mantığını temel alarak geliştirilmiş basit bir dosya yedekleme uygulamasıdır.
Uygulama, cron sisteminin çalışma prensibini örneklemek amacıyla hazırlanmıştır.

## Projenin Amacı

Projenin amacı, belirlenen dosyaların belirli zaman aralıklarında
otomatik olarak yedeklenmesini sağlamak ve yapılan işlemleri
tarih ve saat bilgisiyle kayıt altına almaktır.

## Temel Özellikler

- Zamanlama mantığı `sleep()` fonksiyonu ile sağlanmıştır.
- Yedekleme öncesinde kaynak dosya kontrol edilir.
- Yapılan işlemler `log.txt` dosyasına kaydedilir.
- Linux sistemlerle uyumlu şekilde geliştirilmiştir.

## Kurulum ve Çalıştırma

Programın Linux (Ubuntu 22.04+) ortamında çalıştırılması önerilir.

```bash
cd src
gcc main.c -o backup_tool
./backup_tool
