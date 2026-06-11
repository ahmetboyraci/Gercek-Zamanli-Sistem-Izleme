# Gercek-Zamanli-Sistem-Izleme


\# Uzaktan Eğitim Sistemi - İzleme (Monitoring) Altyapısı



Bu depo, Proxmox VE cluster üzerinde çalışan uzaktan eğitim sisteminin Prometheus ve Grafana kullanılarak izlenmesi için kurulan tüm bileşenlerin adım adım uygulama kodlarını ve servis yapılandırmalarını içerir.



İzleme servisleri merkezi olarak \*\*LXC 115 (bottleneck)\*\* container'ı üzerinde yapılandırılmıştır.



\## İzlenecek Servisler ve Bileşenler

Sistem mimarisinde yer alan ve sırasıyla kurulumu yapılacak tüm bileşenler şunlardır:

1\. HAProxy

2\. PostgreSQL

3\. Node Exporter

4\. Moodle Exporter

5\. NFS

6\. Redis

7\. BigBlueButton (BBB)

8\. Scalelite







\## 1. HAProxy Exporter Kurulumu



HAProxy üzerindeki anlık yük durumunu ve trafik metriklerini Prometheus'un okuyabileceği formata çevirmek için `haproxy\_exporter` aracını kuruyoruz.



\### İndirme ve Dosyaları Hazırlama

Öncelikle exporter'ın derlenmiş güncel sürümünü indirip arşivden çıkarıyoruz. Ardından her yerden çalıştırılabilmesi için sistemin ana komut dizinine (`/usr/local/bin/`) kopyalıyoruz.



```bash

wget \[https://github.com/prometheus/haproxy\_exporter/releases/download/v0.15.0/haproxy\_exporter-0.15.0.linux-amd64.tar.gz](https://github.com/prometheus/haproxy\_exporter/releases/download/v0.15.0/haproxy\_exporter-0.15.0.linux-amd64.tar.gz)

tar xvf haproxy\_exporter-0.15.0.linux-amd64.tar.gz

sudo cp haproxy\_exporter-0.15.0.linux-amd64/haproxy\_exporter /usr/local/bin/





Servis Dosyasını Oluşturma

Exporter'ın arka planda sürekli çalışması ve sunucu yeniden başlatıldığında otomatik açılması için bir systemd servisi oluşturmamız gerekiyor. Dosyayı açıyoruz:





sudo nano /etc/systemd/system/haproxy\_exporter.service





Açılan dosyanın içerisine aşağıdaki yapılandırmayı yapıştırıp kaydedin. Buradaki ExecStart satırı, exporter'a HAProxy'nin istatistik (stats) sayfasının nerede olduğunu belirtir. Kendi sisteminizdeki porta göre (8404 vb.) düzenleyebilirsiniz.





\[Unit]

Description=HAProxy Exporter

Wants=network-online.target

After=network-online.target



\[Service]

User=root

Group=root

Type=simple

ExecStart=/usr/local/bin/haproxy\_exporter --haproxy.scrape-uri="http://localhost:8404/stats;csv"



\[Install]

WantedBy=multi-user.target





\# Servisi başlatma

sudo systemctl daemon-reload

sudo systemctl enable haproxy\_exporter

sudo systemctl start haproxy\_exporter







Adım 2: Bottleneck Container'ında (LXC 115) Prometheus Yapılandırması

Prometheus'un bu metrikleri toplayabilmesi için merkezi izleme container'ınız olan bottleneck içerisindeki prometheus.yml dosyasını açın ve scrape\_configs altına HAProxy hedefini ekleyin.





sudo nano /etc/prometheus/prometheus.yml





Dosyanın sonuna eklenecek yapılandırma kodu:





\- job\_name: 'haproxy'

&#x20;   static\_configs:

&#x20;     - targets: \['HAPROXY\_CONTAINER\_IP:9101']





(Not: HAPROXY\_CONTAINER\_IP kısmını HAProxy sunucunuzun yerel IP adresiyle değiştirin.)



Yapılandırmanın geçerli olması için Prometheus servisini yeniden başlatın:







sudo systemctl restart prometheus







Adım 3: Grafana Dashboard Yükleme (Load)

Grafana arayüzüne giriş yapın.



Sol menüden Dashboards > Import (veya New > Import) seçeneğine tıklayın.



Find and import dashboards... alanına HAProxy için resmi olarak kullanılan 2421 veya sisteminize uygun güncel dashboard ID'sini yazıp Load butonuna basın.

Veri kaynağı (Data Source) olarak Prometheus'u seçerek kurulumu tamamlayın.











\## 2. PostgreSQL İzleme Altyapısı



PostgreSQL veritabanı sunucusunun izleme yapılandırmasını aşağıdaki 3 adımı takip ederek tamamlıyoruz.



\### Adım 1: PostgreSQL Sunucusunda Exporter Kurulumu

Bu komutları doğrudan PostgreSQL'in çalıştığı sunucu veya container üzerinde çalıştırın.



```bash

\# Exporter indirme ve dizine taşıma

wget \[https://github.com/prometheus-community/postgres\_exporter/releases/download/v0.15.0/postgres\_exporter-0.15.0.linux-amd64.tar.gz](https://github.com/prometheus-community/postgres\_exporter/releases/download/v0.15.0/postgres\_exporter-0.15.0.linux-amd64.tar.gz)

tar xvf postgres\_exporter-0.15.0.linux-amd64.tar.gz

sudo cp postgres\_exporter-0.15.0.linux-amd64/postgres\_exporter /usr/local/bin/



\# Servis dosyasını oluşturma

sudo nano /etc/systemd/system/postgres\_exporter.service







Açılan dosyaya aşağıdaki kodları yapıştırın. (Not: kullanici\_adi, sifre ve IP bilgilerini kendi veritabanı ayarlarınıza göre düzenleyin.)







\[Unit]

Description=Prometheus PostgreSQL Exporter

Wants=network-online.target

After=network-online.target



\[Service]

User=postgres

Group=postgres

Type=simple

Environment=DATA\_SOURCE\_NAME="postgresql://kullanici\_adi:sifre@localhost:5432/postgres?sslmode=disable"

ExecStart=/usr/local/bin/postgres\_exporter



\[Install]

WantedBy=multi-user.target







\# Servisi başlatma

sudo systemctl daemon-reload

sudo systemctl enable postgres\_exporter

sudo systemctl start postgres\_exporter









Adım 2: Bottleneck Container'ında (LXC 115) Prometheus Yapılandırması

Merkezi izleme container'ımız olan bottleneck içerisine girip prometheus.yml dosyasını açıyoruz.







sudo nano /etc/prometheus/prometheus.yml





scrape\_configs bölümünün altına PostgreSQL hedefini ekleyin:





\- job\_name: 'postgresql'

&#x20;   static\_configs:

&#x20;     - targets: \['POSTGRESQL\_CONTAINER\_IP:9187']





(Not: POSTGRESQL\_CONTAINER\_IP kısmını veritabanı sunucunuzun yerel IP adresiyle değiştirin.)



Ayarların geçerli olması için Prometheus'u yeniden başlatın:







sudo systemctl restart prometheus









Adım 3: Grafana Dashboard Yükleme (Load)

Grafana arayüzüne giriş yapın.



Sol menüden Dashboards > Import seçeneğine tıklayın.



Find and import dashboards... alanına PostgreSQL için kullandığımız 3520 numaralı ID'yi yazın ve Load butonuna basın.



Çıkan ekranda veri kaynağı (Data Source) olarak Prometheus'u seçip işlemi kaydedin.




## 3. Node Exporter Kurulumu

Sunucuların donanım ve işletim sistemi seviyesindeki (CPU, RAM, Disk, Network) metriklerini toplamak için `node_exporter` aracını kuruyoruz. Bu kurulumun izlemek istediğiniz tüm hedef sunucularda yapılması gerekir.

### Adım 1: Hedef Sunucularda Exporter Kurulumu
Bu komutları metriklerini toplamak istediğiniz ilgili sunucu veya container üzerinde çalıştırın.

```bash
# Exporter indirme ve dizine taşıma
wget [https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz](https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz)
tar xvf node_exporter-1.7.0.linux-amd64.tar.gz
sudo cp node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/

# Servis dosyasını oluşturma
sudo nano /etc/systemd/system/node_exporter.service


Açılan boş dosyaya aşağıdaki servis kodlarını yapıştırın:


[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=root
Group=root
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target



# Servisi başlatma
sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter



Adım 2: Bottleneck Container'ında (LXC 115) Prometheus Yapılandırması
Merkezi izleme container'ımız olan bottleneck içerisine girip prometheus.yml dosyasını açıyoruz.


sudo nano /etc/prometheus/prometheus.yml


scrape_configs bölümünün altına Node Exporter hedeflerini ekleyin. Birden fazla sunucuyu tek job altında virgülle ayırarak ekleyebilirsiniz:


- job_name: 'node_exporter'
    static_configs:
      - targets: ['SUNUCU_1_IP:9100', 'SUNUCU_2_IP:9100']


Ayarların geçerli olması için Prometheus'u yeniden başlatın:


sudo systemctl restart prometheus



Adım 3: Grafana Dashboard Yükleme (Load)
Grafana arayüzüne giriş yapın.

Sol menüden Dashboards > Import seçeneğine tıklayın.

Find and import dashboards... alanına dünya genelinde en yaygın kullanılan Node Exporter dashboard kodu olan 1860 (veya alternatif olarak 11074) yazın ve Load butonuna basın.

Çıkan ekranda veri kaynağı (Data Source) olarak Prometheus'u seçip işlemi tamamlayın.




## 4. Moodle İzleme Altyapısı (Moodle Exporter)

Uzaktan eğitim sisteminin temeli olan Moodle LMS'in istatistiklerini (aktif kullanıcılar, kurs sayıları, anlık oturumlar vb.) çekmek için `moodle_exporter` kurulumunu doğrudan izleme merkezimiz olan **bottleneck** container'ında yapıyoruz.

### Adım 1: Bottleneck Container'ında Exporter Kurulumu

```bash
# Exporter dosyasını indirme ve yetkilendirme (Kullandığınız sürüme/kaynağa göre linki güncelleyebilirsiniz)
wget [https://github.com/mintel/moodle_exporter/releases/download/v1.0.0/moodle_exporter-linux-amd64](https://github.com/mintel/moodle_exporter/releases/download/v1.0.0/moodle_exporter-linux-amd64)
chmod +x moodle_exporter-linux-amd64
sudo mv moodle_exporter-linux-amd64 /usr/local/bin/moodle_exporter

# Servis dosyasını oluşturma
sudo nano /etc/systemd/system/moodle_exporter.service



Açılan dosyaya aşağıdaki kodları yapıştırın. MOODLE_URL ve MOODLE_TOKEN değerlerini kendi sisteminizde oluşturduğunuz Web Servis token'ına göre düzenleyin:


[Unit]
Description=Moodle Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=root
Group=root
Type=simple
Environment="MOODLE_URL=[https://sizin-moodle-adresiniz.com](https://sizin-moodle-adresiniz.com)"
Environment="MOODLE_TOKEN=sizin_moodle_webservice_tokeniniz"
ExecStart=/usr/local/bin/moodle_exporter

[Install]
WantedBy=multi-user.target




# Servisi başlatma
sudo systemctl daemon-reload
sudo systemctl enable moodle_exporter
sudo systemctl start moodle_exporter


Adım 2: Prometheus Yapılandırması
Moodle exporter ile Prometheus aynı container (bottleneck) içerisinde çalıştığı için hedef adresi localhost olarak ayarlayacağız. Prometheus yapılandırma dosyasını açın:



sudo nano /etc/prometheus/prometheus.yml



scrape_configs bölümünün altına aşağıdaki yapılandırmayı ekleyin:



- job_name: 'moodle'
    static_configs:
      - targets: ['localhost:9438']



(Not: 9438 portu Moodle Exporter için yaygın olarak kullanılan porttur. Eğer farklı bir port kullandıysanız güncelleyin.)


Ayarların geçerli olması için Prometheus'u yeniden başlatın:



sudo systemctl restart prometheus




Adım 3: Grafana Dashboard Yükleme (Load)
Grafana arayüzüne giriş yapın.

Sol menüden Dashboards > Import seçeneğine tıklayın.

Moodle için hazırladığınız/kullandığınız özel dashboard JSON dosyasını yükleyin (Upload JSON file) veya doğrudan Dashboard ID'sini girip Load butonuna basın.

Veri kaynağı (Data Source) olarak Prometheus'u seçerek yapılandırmayı tamamlayın.






## 5. NFS İzleme Altyapısı

NFS (Network File System) sunucusunun disk performansını ve dosya paylaşım istatistiklerini izlemek için gerekli kurulumu 3 aşamada tamamlıyoruz.

### Adım 1: NFS Sunucusunda Exporter Kurulumu
Bu komutları doğrudan NFS dosya paylaşım servisinin çalıştığı sunucu üzerinde çalıştırın.

```bash
# Exporter indirme ve dizine taşıma (Yaygın kullanılan NFS exporter derlemesi)
wget [https://github.com/treydock/nfs_exporter/releases/download/v0.5.2/nfs_exporter-0.5.2.linux-amd64.tar.gz](https://github.com/treydock/nfs_exporter/releases/download/v0.5.2/nfs_exporter-0.5.2.linux-amd64.tar.gz)
tar xvf nfs_exporter-0.5.2.linux-amd64.tar.gz
sudo cp nfs_exporter-0.5.2.linux-amd64/nfs_exporter /usr/local/bin/

# Servis dosyasını oluşturma
sudo nano /etc/systemd/system/nfs_exporter.service




Açılan boş dosyaya aşağıdaki servis kodlarını yapıştırın:




[Unit]
Description=NFS Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=root
Group=root
Type=simple
ExecStart=/usr/local/bin/nfs_exporter

[Install]
WantedBy=multi-user.target



# Servisi başlatma
sudo systemctl daemon-reload
sudo systemctl enable nfs_exporter
sudo systemctl start nfs_exporter



Adım 2: Bottleneck Container'ında (LXC 115) Prometheus Yapılandırması
Merkezi izleme container'ımız olan bottleneck içerisine girip prometheus.yml dosyasını açıyoruz.



sudo nano /etc/prometheus/prometheus.yml


scrape_configs bölümünün altına NFS hedefini ekleyin:



- job_name: 'nfs'
    static_configs:
      - targets: ['NFS_SUNUCU_IP:9273']




(Not: NFS_SUNUCU_IP kısmını NFS sunucunuzun yerel IP adresiyle değiştirin. 9273 portu nfs_exporter için varsayılan porttur.)


Ayarların geçerli olması için Prometheus'u yeniden başlatın:



sudo systemctl restart prometheus



Adım 3: Grafana Dashboard Yükleme (Load)
Grafana arayüzüne giriş yapın.

Sol menüden Dashboards > Import seçeneğine tıklayın.

NFS metrikleri için kullandığınız özel JSON dosyasını yükleyin veya genel geçerli bir NFS Dashboard ID'si girip Load butonuna basın.

Çıkan ekranda veri kaynağı (Data Source) olarak Prometheus'u seçip işlemi tamamlayın.







## 6. Redis İzleme Altyapısı

Sistemin önbellek (cache) ve oturum yönetimini sağlayan Redis sunucusunun bellek kullanımını, bağlantılarını ve performans metriklerini izlemek için `redis_exporter` kurulumunu yapıyoruz.

### Adım 1: Redis Sunucusunda Exporter Kurulumu
Bu komutları doğrudan Redis servisinin çalıştığı sunucu veya container üzerinde çalıştırın.

```bash
# Exporter indirme ve dizine taşıma
wget [https://github.com/oliver006/redis_exporter/releases/download/v1.55.0/redis_exporter-v1.55.0.linux-amd64.tar.gz](https://github.com/oliver006/redis_exporter/releases/download/v1.55.0/redis_exporter-v1.55.0.linux-amd64.tar.gz)
tar xvf redis_exporter-v1.55.0.linux-amd64.tar.gz
sudo cp redis_exporter-v1.55.0.linux-amd64/redis_exporter /usr/local/bin/

# Servis dosyasını oluşturma
sudo nano /etc/systemd/system/redis_exporter.service




Açılan dosyaya aşağıdaki kodları yapıştırın. (Not: Eğer Redis sunucunuzda şifre kullanıyorsanız, [Service] bloğunun altına Environment="REDIS_PASSWORD=sizin_sifreniz" satırını eklemelisiniz.)



[Unit]
Description=Redis Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=root
Group=root
Type=simple
ExecStart=/usr/local/bin/redis_exporter -redis.addr redis://localhost:6379

[Install]
WantedBy=multi-user.target




# Servisi başlatma
sudo systemctl daemon-reload
sudo systemctl enable redis_exporter
sudo systemctl start redis_exporter



Adım 2: Bottleneck Container'ında (LXC 115) Prometheus Yapılandırması
Merkezi izleme container'ımız olan bottleneck içerisine girip prometheus.yml dosyasını açıyoruz.



sudo nano /etc/prometheus/prometheus.yml



scrape_configs bölümünün altına Redis hedefini ekleyin:



- job_name: 'redis'
    static_configs:
      - targets: ['REDIS_SUNUCU_IP:9121']




(Not: REDIS_SUNUCU_IP kısmını Redis sunucunuzun yerel IP adresiyle değiştirin. 9121 portu redis_exporter için varsayılan porttur.)


Ayarların geçerli olması için Prometheus'u yeniden başlatın:



sudo systemctl restart prometheus





Adım 3: Grafana Dashboard Yükleme (Load)
Grafana arayüzüne giriş yapın.

Sol menüden Dashboards > Import seçeneğine tıklayın.

Find and import dashboards... alanına Redis için yaygın olarak kullanılan ve resmi desteklenen 763 numaralı ID'yi yazıp Load butonuna basın.

Çıkan ekranda veri kaynağı (Data Source) olarak Prometheus'u seçip işlemi tamamlayın.




## 7. BigBlueButton (BBB) İzleme Altyapısı

Canlı ders platformu BigBlueButton'ın anlık katılımcı sayısı, aktif odalar, mikrofon/kamera kullanımları ve genel performansını izlemek için `bigbluebutton-exporter` kurulumunu yapıyoruz.

### Adım 1: BBB Sunucusunda Exporter Kurulumu
Bu komutları doğrudan BigBlueButton servisinin çalıştığı sunucu üzerinde çalıştırın.

```bash
# Exporter indirme ve dizine taşıma (Go tabanlı yaygın BBB exporter derlemesi)
wget [https://github.com/Kichiyaki/BigBlueButton-Exporter/releases/download/v0.1.2/bigbluebutton-exporter_0.1.2_linux_amd64.tar.gz](https://github.com/Kichiyaki/BigBlueButton-Exporter/releases/download/v0.1.2/bigbluebutton-exporter_0.1.2_linux_amd64.tar.gz)
tar xvf bigbluebutton-exporter_0.1.2_linux_amd64.tar.gz
sudo cp bigbluebutton-exporter /usr/local/bin/

# Servis dosyasını oluşturma
sudo nano /etc/systemd/system/bigbluebutton-exporter.service


Açılan dosyaya aşağıdaki kodları yapıştırın.
(Önemli Not: BBB Secret anahtarınızı ve URL'nizi öğrenmek için sunucuda bbb-conf --secret komutunu çalıştırabilirsiniz. Çıkan sonuçları aşağıdaki API_BASE_URL ve API_SECRET kısımlarına yazın.)



[Unit]
Description=BigBlueButton Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=root
Group=root
Type=simple
Environment="API_BASE_URL=[https://sizin-bbb-adresiniz.com/bigbluebutton/api/](https://sizin-bbb-adresiniz.com/bigbluebutton/api/)"
Environment="API_SECRET=sizin_bbb_secret_anahtariniz"
ExecStart=/usr/local/bin/bigbluebutton-exporter

[Install]
WantedBy=multi-user.target




# Servisi başlatma
sudo systemctl daemon-reload
sudo systemctl enable bigbluebutton-exporter
sudo systemctl start bigbluebutton-exporter




Adım 2: Bottleneck Container'ında (LXC 115) Prometheus Yapılandırması
Merkezi izleme container'ımız olan bottleneck içerisine girip prometheus.yml dosyasını açıyoruz.




sudo nano /etc/prometheus/prometheus.yml



scrape_configs bölümünün altına BBB hedefini ekleyin:




- job_name: 'bigbluebutton'
    static_configs:
      - targets: ['BBB_SUNUCU_IP:9688']




(Not: BBB_SUNUCU_IP kısmını BBB sunucunuzun yerel IP adresiyle değiştirin. 9688 portu bu exporter için kullanılan varsayılan porttur.)


Ayarların geçerli olması için Prometheus'u yeniden başlatın:




sudo systemctl restart prometheus





Adım 3: Grafana Dashboard Yükleme (Load)
Grafana arayüzüne giriş yapın.

Sol menüden Dashboards > Import seçeneğine tıklayın.

BigBlueButton izleme ekranı için kullandığınız özel JSON dosyasını yükleyin veya genel geçerli BBB Dashboard ID'lerinden birini (örneğin 13264) girip Load butonuna basın.

Çıkan ekranda veri kaynağı (Data Source) olarak Prometheus'u seçip işlemi tamamlayın.





## 8. Scalelite İzleme Altyapısı

BigBlueButton sunucularını kümeleyen (cluster) ve yük dengelemesini sağlayan Scalelite sunucusunun durumunu, sunucu havuzundaki aktif/pasif BBB nodelarını izlemek için `scalelite-exporter` kurulumunu yapıyoruz.

### Adım 1: Scalelite Sunucusunda Exporter Kurulumu
Bu komutları doğrudan Scalelite servisinin çalıştığı sunucu üzerinde çalıştırın.

```bash
# Exporter indirme ve dizine taşıma
wget [https://github.com/wikitome/scalelite-exporter/releases/download/v1.0.0/scalelite-exporter-linux-amd64](https://github.com/wikitome/scalelite-exporter/releases/download/v1.0.0/scalelite-exporter-linux-amd64)
chmod +x scalelite-exporter-linux-amd64
sudo mv scalelite-exporter-linux-amd64 /usr/local/bin/scalelite-exporter

# Servis dosyasını oluşturma
sudo nano /etc/systemd/system/scalelite-exporter.service




Açılan dosyaya aşağıdaki kodları yapıştırın.
(Not: Scalelite sunucunuzun kullandığı Redis adresini ve eğer korumalıysa şifresini REDIS_URL kısmına tanımlamanız gerekir.)




[Unit]
Description=Scalelite Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=root
Group=root
Type=simple
Environment="REDIS_URL=redis://localhost:6379/0"
ExecStart=/usr/local/bin/scalelite-exporter

[Install]
WantedBy=multi-user.target




# Servisi başlatma
sudo systemctl daemon-reload
sudo systemctl enable scalelite-exporter
sudo systemctl start scalelite-exporter



Adım 2: Bottleneck Container'ında (LXC 115) Prometheus Yapılandırması
Merkezi izleme container'ımız olan bottleneck içerisine girip prometheus.yml dosyasını açıyoruz.



sudo nano /etc/prometheus/prometheus.yml



scrape_configs bölümünün altına Scalelite hedefini ekleyin:




- job_name: 'scalelite'
    static_configs:
      - targets: ['SCALELITE_SUNUCU_IP:9274']




(Not: SCALELITE_SUNUCU_IP kısmını Scalelite sunucunuzun yerel IP adresiyle değiştirin. 9274 portu bu exporter için kullanılan varsayılan porttur.)


Ayarların geçerli olması için Prometheus'u yeniden başlatın:




sudo systemctl restart prometheus






Adım 3: Grafana Dashboard Yükleme (Load)
Grafana arayüzüne giriş yapın.

Sol menüden Dashboards > Import seçeneğine tıklayın.

Scalelite havuz durumu ve yük dağılımı için hazırladığınız özel JSON dosyasını yükleyin veya topluluk tarafından paylaşılan Scalelite Dashboard ID'sini girip Load butonuna basın.

Çıkan ekranda veri kaynağı (Data Source) olarak Prometheus'u seçip işlemi tamamlayın.
















