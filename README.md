# Bilişim Kulübü Sunucusu

- **Ad Soyad:** Elif Ece Kısa
- **Port:** 8054

## Adımlar

**Adım 0 — Depo:** GitHub'da bsat-kulup-sunucu adında herkese açık bir depo açtım. WSL'e Ubuntu kurdum, SSH anahtarı oluşturup GitHub'a ekledim ve depoyu git clone ile bilgisayarıma indirdim.

**Adım 1 — Makineyi tanıma:** free -h ile belleğe, df -h / ile diske, nproc ile çekirdek sayısına, ip -br a ile IP adresime baktım. Makinede 7.6 GB bellek ve 12 çekirdek var, diskin %1'i dolu, IP adresim 172.20.154.169.

**Adım 2 — Kulüp klasörü:** kulup adında bir grup oluşturup kendimi usermod -aG ile bu gruba ekledim. /srv/kulup klasörünü açtım, sahibini kendim ve grubunu kulup yaptım, chmod 775 ile izinlerini drwxrwxr-x olarak ayarladım.

**Adım 3 — Nginx:** Nginx'i apt ile kurdum. Ayar dosyasında portu 80'den 8054'e, sayfa klasörünü /srv/kulup olarak değiştirdim. nginx -t ile ayarı test ettim, systemctl ile yeniden başlattım ve açılışta başlaması için enable yaptım.

**Adım 4 — Duyuru betiği ve cron:** duyurular.txt dosyasındaki duyuruları HTML sayfasına çeviren duyuru.sh betiğini tamamladım. Satır sayısı için cat ve wc -l'yi boruyla, tarih için date komutunu kullandım. Betiği crontab ile 5 dakikada bir çalışacak şekilde ayarladım ve yeni eklediğim duyurunun sayfada göründüğünü kontrol ettim.

**Adım 5 — Ağdan kontrol:** ss -tln ve grep ile Nginx'in 8054 portunu dinlediğini gördüm. curl -I ile istek gönderdim ve 200 OK yanıtı aldım. Sayfayı tarayıcıda da açtım.

**Adım 6 — Günlükler:** journalctl ile Nginx servisinin günlüğüne, tail ile erişim günlüğüne baktım. Erişim günlüğünde tarayıcının yanlışlıkla https ile gönderdiği isteklerin 400 hatası aldığını, curl ile gönderdiğim isteklerin ise 200 aldığını gördüm.

**Adım 7 — Yedek:** /srv/kulup klasörünü tar ile sıkıştırıp ~/yedek klasörüne tarihli bir arşiv olarak kaydettim. Arşivi açmadan tar -tzf ile içindekileri listeledim.

## Yapay zekâ kullanımı
Ödev boyunca Claude'u kullandım. WSL ve SSH kurulumunda, komutların ne işe yaradığını öğrenmede, karşılaştığım hataları (tarayıcıdaki https hatası, cron'un çalışmaması) çözmede ve komut çıktılarını okumayı öğrenmede yardım aldım. README'deki cümleleri yazarken Claude'un örnek cümlelerinden yardım aldım. Komutları kendim çalıştırdım ve çıktıları kendim inceledim.
