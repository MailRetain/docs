# MailRetain

[English](https://github.com/MailRetain/docs/blob/main/README.md) · **Türkçe** · [Deutsch](https://github.com/MailRetain/docs/blob/main/README.de.md) · [العربية](https://github.com/MailRetain/docs/blob/main/README.ar.md)

Kurumlar için **%100 kendi sunucunuzda (self-hosted)** çalışan, şifreli, hızlı aranabilir ve doğrulanabilir e-posta arşivleme sistemi.

[Web Sitesi](https://mailretain.com) · [Lisans Portalı](https://license.mailretain.com)

---

## Öne Çıkan Özellikler

- **Salt Okunur Posta Kaynakları:** Microsoft 365 (Microsoft Graph delta eşitleme), Google Workspace (Gmail API Domain-Wide Delegation), IMAP (doğrulanmış TLS), gerçek zamanlı **SMTP Journal** ve geçmiş **EML / MBOX** aktarımı.
- **Hızlı Arama ve Tekilleştirme:** OpenSearch tam metin arama, TXT/CSV ve opsiyonel izole **Apache Tika** servisiyle PDF/DOCX ek içi arama, `SHA-256` içerik tekilleştirme ve CSP + sandbox korumalı HTML önizleme.
- **Çok Katmanlı Şifreleme:** Her ileti ve ek ayrı 256-bit rastgele DEK (`sio` / DARE v2) ile şifrelenir ve 256-bit `ARCHIVE_KEK` ile `AES-256-GCM` zarf şifrelemeyle sarmalanır. Veritabanı sırları `HKDF-SHA256` + satır bağlamı (AAD) ile mühürlenir.
- **Çoklu Hedef Şifreli Cron Yedekleme:** Birincil arşiv yerel diskte hızla çalışırken; şifreli ve bütünlüğü doğrulanmış yedekler ayrı Cron planlarıyla **Yerel Disk**, **S3 (WORM uyumlu)**, **SMB/NAS** ve **FTP/FTPS** hedeflerine aktarılır.
- **Uyum ve Kanıt:** Saklama politikaları, yasal koruma (Legal Hold), katı rol ayrımı, parola + TOTP 2FA koruması, değiştirilemez denetim günlüğü ve **Ed25519** imzalı kanıt paketi (`manifest.json`, `signature.ed25519`, `message.eml`).
- **Çok Dilli Arayüz:** Türkçe, İngilizce, Almanca ve Arapça arayüz; açık ve koyu tema.

---

## Gereksinimler

- **İşletim Sistemi:** Linux sunucu (`x86_64` veya `arm64`)
- **Yazılım:** Docker Engine, Docker Compose v2 (`docker compose`), Bash, `curl`, `openssl`
- **Donanım:** En az 2 vCPU, önerilen **4 GB+ RAM** (Apache Tika etkinleştirilecekse ek 1 GB RAM önerilir) ve Docker veri diski için en az **5 GiB** boş alan

---

## Kurulum

MailRetain hazır konteyner paketi (`ghcr.io/mailretain/mailretain`) ve resmi kurulum betiği üzerinden kurulur.

### 1. Tek Komutla Kurulum

Kurulum betiği gerekli dağıtım dosyalarını indirip `SHA256SUMS` ile doğrular, hazır Docker imajlarını çeker ve servisleri başlatır:

```sh
curl -fsSL https://mailreta.in/install.sh | bash
```

- Kurulum `root` için `/opt/mailretain`, normal kullanıcı için `~/mailretain` dizinine yapılır. Farklı bir dizin için `MAILRETAIN_DIR=/srv/mailretain` ortam değişkeni verilebilir.
- Belirli bir sürüme sabitlemek için kurulum dizinindeki `.env` dosyasında `ARCHIVE_VERSION=v1.0.6` tanımlanabilir.
- Betik disk alanını, Linux `vm.max_map_count` değerini, TLS erişimini ve en fazla 120 saniye saat farkını denetler. İlk çalıştırmada `.env` içinde rastgele `POSTGRES_PASSWORD`, `ARCHIVE_KEK`, `INSTALLATION_SEED` ve `EVIDENCE_SEED` anahtarlarını üretir. Tüm değişken açıklamaları kurulum dizinindeki `.env.example` dosyasındadır.

> **KRİTİK — `ARCHIVE_KEK` Anahtarını Sunucu Dışında Saklayın:**
> `.env` içindeki 256-bit `ARCHIVE_KEK` tüm arşiv nesnelerini, veritabanı sırlarını ve yedek setlerini şifreler. Bu anahtar yedeklerin içine **dahil edilmez**; anahtar kaybolursa yedekler çözülemez. Bir kopyasını mutlaka şifre yöneticinizde veya çevrimdışı kasada saklayın.

### 2. İlk Yönetici ve Web Arayüzü

Kurulum tamamlandığında terminalde gösterilen HTTPS adresini (`https://<sunucu-ip>:8443` veya yerelde `https://localhost:8443`) tarayıcıda açın, terminalde basılan 1 saat geçerli tek kullanımlık kurulum kodunu girerek ilk yönetici hesabını oluşturun ve TOTP 2FA'yı etkinleştirin.

Yeni kurulum kodu gerekirse kurulum dizininde şu komutu çalıştırın (önceki kod geçersiz olur; ilk yönetici kaydı tamamlandığında kod üretimi kapanır):

```sh
docker compose exec archive /archive bootstrap-code
```

### 3. Ağ, HTTPS ve Ters Proxy Ayarları

- Varsayılan olarak düz HTTP (`8080`) yalnızca `127.0.0.1` üzerinde, HTTPS (`8443`) ise tüm arayüzlerde (`ARCHIVE_BIND=0.0.0.0`) yerel TLS sertifikasıyla dinlenir.
- Oturum çerezleri `Secure` olduğu için web ve yönetim panelleri yalnızca HTTPS üzerinden çalışır.
- Özel bir alan adı veya IP ile erişim için `.env` içinde `PUBLIC_HOST=arsiv.ornek.com` (veya `PUBLIC_URL` + `TLS_HOSTS`) ayarlanabilir.
- Önüne Nginx, Caddy, Traefik veya Cloudflare Tunnel koyduğunuzda doğrudan `8443` erişimini kapatmak için `.env` içinde `ARCHIVE_BIND=127.0.0.1` yapıp `docker compose up -d` çalıştırmanız yeterlidir.
- OpenSearch kimlik doğrulaması yalnızca dahili Compose ağı için kapalıdır; Compose ağına güvenilmeyen ek servisler bağlamayın.

---

## Opsiyonel Servis Profilleri

Temel kurulum `archive`, `postgres` ve `opensearch` servisleriyle hafif biçimde başlar. Kurulum dizinindeki (`/opt/mailretain` veya `~/mailretain`) hazır Compose katmanlarıyla ek özellikleri etkinleştirebilirsiniz:

### PDF ve DOCX Ek İçi Arama — İzole Apache Tika (`tika.yaml`)

TXT ve CSV ekleri varsayılan olarak doğrudan dizinlenir. **PDF ve DOCX** eklerinin içeriğinde tam metin arama yapabilmek için izole Apache Tika profilini etkinleştirin:

```sh
docker compose -f compose.yaml -f tika.yaml up -d
```

- Tika ayrı bir JVM konteyneri (`1 GB RAM / 1 vCPU`) olarak çalışır ve güvenilmeyen belgeleri ayrıştırdığı için internete kapalı `parsing` iç ağı, `read_only` dosya sistemi ve `cap_drop: ALL` kısıtlarıyla izole edilmiştir.
- Kaynak verimliliği ve saldırı yüzeyini dar tutmak amacıyla varsayılan olarak kapalı gelir; sonradan açıldığında yönetim panelinden arama dizini yeniden oluşturularak eski PDF/DOCX ekleri de taranabilir.

### Gerçek Zamanlı SMTP Journal (`journal.yaml`)

İletileri kullanıcı silmeden önce gerçek zamanlı yakalamak için SMTP Journal portunu yayımlayın (`JOURNAL_BIND` ve `JOURNAL_PORT` isteğe bağlı olarak `.env` üzerinden ayarlanabilir):

```sh
docker compose -f compose.yaml -f journal.yaml up -d
```

### Kurum TLS Sertifikası (`tls.yaml`)

Kendi imzalı sertifika yerine kurum sertifikanızı kullanmak için `cert.pem` (tam zincir) ve `key.pem` dosyalarını `uid 10001` tarafından okunabilir bir dizine koyup `TLS_DIR` tanımlayın:

```sh
TLS_DIR=/etc/mailretain/tls docker compose -f compose.yaml -f tls.yaml up -d
```

### Yönetim Panelinden Tek Tıkla Güncelleme (`updater.yaml`)

İmzalı sürüm güncellemelerini doğrudan yönetim panelinden tetiklemek için sidecar servisini ekleyebilirsiniz:

```sh
docker compose -f compose.yaml -f updater.yaml up -d
```

> Birden fazla katmanı birlikte kullanmak için `-f` parametrelerini yan yana ekleyebilirsiniz (ör. `docker compose -f compose.yaml -f tika.yaml -f journal.yaml up -d`).

---

## Lisanslama ve Aktivasyon

MailRetain kurulumu **lisans kurulumu gerektirmeden** hemen çalışır. Lisans mekanizması arşiv şifrelemesinden tamamen bağımsızdır ve e-posta verilerinize hiçbir zaman erişmez.

### Ücretsiz Sürüm (Süresiz)

Her yeni kurulum varsayılan olarak Ücretsiz sürümde başlar:

- **3 etkin posta hesabı** ve **2 portal kullanıcısına** kadar süresiz ücretsizdir.
- **Dışarıya sıfır ağ bağlantısı** yapar (kapalı ağlarda doğrudan çalışır).
- Microsoft 365, Google Workspace, IMAP, EML/MBOX aktarımı, OpenSearch + Tika arama, çoklu Cron yedekleme, saklama politikaları, yasal koruma, imzalı kanıt paketi ve 2FA dahildir.

### Kurumsal / Ücretli Lisans

Daha fazla hesap veya kullanıcı gerektiğinde lisans, kurumun **etkin posta hesabı** ve **portal kullanıcısı** sayısına (veya sınırsız portal kullanıcısına) göre boyutlanır; gerçek zamanlı **SMTP Journal** dahil tüm özellikler açılır. Özellik kilitli karmaşık paket katmanları yoktur.

### Aktivasyon Seçenekleri

1. **Çevrimiçi Aktivasyon (Önerilen):**
   - Yönetim panelindeki **Lisans** ekranından veya `.env` içinde `LICENSE_ID` tanımlayarak etkinleştirilir.
   - Dışarıya yalnızca Lisans ID, kurulum açık anahtarı ve imzalı kira bilgisi `license.mailretain.com` ile doğrulanır; hiçbir e-posta, ek veya kullanıcı bilgisi dışarı çıkmaz.
2. **%100 Çevrimdışı (Air-Gapped) Aktivasyon:**
   - İnternete kapalı sunucular için Ed25519 imzalı lisans dosyası yönetim panelinden veya kurulum dizininde aşağıdaki komutlarla yüklenebilir:
     ```sh
     # Kurulum açık anahtarını dışa aktar (lisans talebi için)
     docker compose exec archive /archive license public

     # İmzalı çevrimdışı lisans dosyasını doğrula ve yükle
     docker compose exec -T archive /archive license verify < license.json
     docker compose exec -T archive /archive license install < license.json

     # Aktif lisans durumunu görüntüle
     docker compose exec archive /archive license status
     ```

### Lisans Süresi Dolduğunda Ne Olur?

- Yalnızca **yeni ileti alımı** durur.
- Mevcut arşivdeki tüm iletilere **okuma, tam metin arama, orijinal EML indirme, imzalı kanıt paketi oluşturma, yeniden indeksleme ve yedek erişimi** yetki denetimiyle süresiz olarak devam eder.
- Lisans talebi, kota güncellemesi ve kurumsal destek için [mailretain.com](https://mailretain.com), [license.mailretain.com](https://license.mailretain.com) veya `info@mailretain.com` üzerinden iletişime geçebilirsiniz.

---

## Giriş, Kurumsal SSO (OIDC) ve Kurtarma

- **Kurumsal SSO (OIDC):** Kurulum dizinindeki `.env` dosyasında `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` ve `OIDC_REDIRECT_URL` değerlerini doldurup (Microsoft Entra ID, Google Workspace, Keycloak, Okta vb. uyumlu) `docker compose up -d` çalıştırın. Ayrıcalıklı yönetici rolleri için sağlayıcı MFA kanıtı gerekir (`OIDC_MFA_ACR` değerini yalnızca MFA zorunlu bir bağlama bağlayın). Yeni OIDC hesaplarına kendiliğinden posta kutusu erişimi verilmez.
- **Yerel Kurtarma Kodu:** Kimlik sağlayıcısı erişilemez olduğunda dahi ilk yönetici olarak giriş yapmak için kurulum dizininde şu komutu çalıştırın:
  ```sh
  docker compose exec archive /archive recovery-code
  ```
  Tarayıcıda yönetici adı, parola ve bu kodu girin (15 dakika geçerli ve tek kullanımlıktır). Tarayıcı oturumları 8 saat sürer. HTTP Basic kimlik doğrulaması desteklenmez.

---

## Güncelleme, Durdurma ve Geri Dönüş

Aşağıdaki komutların tümü kurulum dizininde (`/opt/mailretain` veya `~/mailretain`) çalıştırılır.

### Çevrimiçi İmzalı Güncelleme

`upgrade.sh` sürüm meta verisinin Ed25519 imzasını ve güvenilen imaj deposunu doğrular, şema uyumluluğunu denetler, yükseltme öncesi otomatik yedek alır ve yeni sürüm sağlıklı ayağa kalkmazsa önceki sürüme geri döner:

```sh
./upgrade.sh --online
```

### Çevrimdışı İmzalı Güncelleme

İmzalı `mailretain-<sürüm>-offline.tar.gz` paketini çevrimdışı sunucuya aktarıp boş bir dizine açın ve kurulum dizinindeki güvenilir açık anahtarla doğrulayarak güncelleyin:

```sh
./upgrade.sh /tam/yol/paket-dizini "$PWD/release-public.pem"
```

### Durdurma ve Geri Dönüş

- `docker compose down` konteynerleri ve ağı kaldırır; kalıcı birimler (`archive`, `backup`, `database`, `search`) ve `.env` korunur. Gerçek verilerde birimleri silen `-v` seçeneğini kullanmayın.
- Aynı imajla yeniden başlatmak için `docker compose up -d --no-build` çalıştırın.
- Yükseltme öncesinde mevcut imajı saklamak ve şema uyumluysa geri dönmek için:
  ```sh
  docker tag "$(docker compose images -q archive)" mailretain:previous
  # Geri dönüş:
  docker tag mailretain:previous "$(docker compose config --images archive)"
  docker compose up -d --no-build --force-recreate archive
  ```
