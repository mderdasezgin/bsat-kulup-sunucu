m


# Bilişim Kulübü duyuruları

Muhammed Derda Sezgin · Port 8372
0. GitHub'da oluşturduğum depoyu SSH ile Ubuntu'ya indirdim ve kanitlar klasörünü oluşturdum.
1. Bellek, disk, işlemci ve ağ bilgileri 1-makine.txt içinde yer alıyor.
2. Sayfanın klasörü /srv/kulup. Kulüp grubu buraya dosya yazabiliyor, diğer kullanıcılar sadece okuyup klasöre girebiliyor.
3. Nginx, 8372 numaralı porttan bu klasördeki sayfayı sunuyor.
4. Her duyuruyu ayrı satıra yazdım. duyuru.sh satırları sayıp listeyi oluşturuyor. Cron bunu beş dakikada bir tekrarlıyor.
5. ss ile portun açık olup olmadığına, curl ile sayfanın yanıtına bakılıyor.
6. Servisin ne zaman başladığını ve sayfaya gelen istekleri iki ayrı günlükte görebiliyorum.
7. Tarihli yedek ev dizinindeki yedek klasöründe. tar -tzf ile arşivi açmadan dosyaları görebiliyorum.
8. Komutların çıktıları kanitlar klasöründe, sayfayı üreten betik ve duyurular ana dizinde.GitHub'da açtığım depoyu SSH ile Ubuntu'ya indirdim ve kanitlar klasörünü oluşturdum.
Kurulum ve kanıt toplama adımlarını otomatikleştiren yardımcıyı, duyuru betiğini ve README taslağını hazırlarken ChatGPT’den destek aldım.
