# BSAT Dönem Ödevi - Kulüp Sunucusu

**Ad Soyad:** Osama Ahmad

**Port:** 8560

## Adım 0 - Depo Hazırlığı
Ubuntu ve Git kurulumunu yaptım. GitHub deposu oluşturdum ve SSH anahtarı ile bağlantı kurdum.

## Adım 1 - Makine Bilgileri
Linux ortamının bellek, disk, işlemci ve ağ bilgilerini inceledim. Komut çıktılarını kanıt dosyasına kaydettim.

## Adım 2 - Kulüp Klasörü
kulup grubunu ve /srv/kulup klasörünü oluşturdum. Klasörün sahipliğini ve izinlerini 775 olarak ayarladım.

## Adım 3 - Nginx
Nginx web sunucusunu kurdum. Sunucunun portunu 8560, web sayfasının dizinini /srv/kulup olarak ayarladım.

## Adım 4 - Duyuru Betiği ve Cron
Duyuruların HTML sayfasına aktarılması için Bash betiğini hazırladım. Cron ile betiğin her 5 dakikada bir çalışmasını sağladım ve yeni duyuru ekleyerek test ettim.

## Adım 5 - Ağ Kontrolü
ss ve curl komutlarıyla sunucunun portunu ve HTTP yanıtını kontrol ettim. 200 OK yanıtını aldım.

## Adım 6 - Sunucu Günlükleri
Nginx servis ve erişim günlüklerinin son beş satırını inceleyerek kanıt dosyasına kaydettim.

## Adım 7 - Yedekleme
Web sayfasının bulunduğu klasörün tarihli ve sıkıştırılmış yedeğini oluşturdum. Arşiv içeriğini kontrol ettim.


