<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/41254b9f-8073-4bb7-8bf6-79dca0182b5e" />

# FLOP Testnet GPU Miner Kurulum Kılavuzu

**Son güncelleme:** 27 Kasım 2026 · **Dil:** Türkçe · **Versiyon:** 1.0

---

## Giriş

Bu kılavuz, FLOP Network Testnet'inde GPU miner çalıştırmak isteyen operatörler için baştan sona kurulum rehberidir. Vast.ai gibi platformlardan kart kiralayarak başlayacak kullanıcıları hedefler, kendi GPU sunucusu olanlar da aynı akışı izleyebilir.

### Testnet durumu (27 Kasım 2026)

- Ağ 24 Kasım 2026'da canlıya alındı
- 8 model kayıtlı (ana model Qwen3-8B)
- Agent faucet aktif, voucher kazanım sistemi henüz devrede değil
- Testnet ~90 gün sürecek, mainnet Q1 2027 hedefli

### Maliyet özeti (aylık, 24/7)

| Bileşen | Düşük | Orta | Yüksek |
|---------|-------|------|--------|
| GPU kira (Vast.ai Community Cloud) | $180 (RTX 3090) | $260 (RTX 4090) | $720 (RTX 5090) |
| Domain (named Cloudflare tunnel için) | $1.50-10 | $10 | $10 |
| Toplam aylık | ~$182 | ~$270 | ~$730 |
| 90 günlük toplam (testnet süresi) | **~$545** | **~$810** | **~$2190** |

### Mevcut ekonomik gerçek

Testnet canlı veriye göre (flopscan.io/miner, 27 Kasım 2026):

| Kart | Kalibre H100E | CAP (G_N/S) | Günlük bütçe potansiyeli |
|------|--------------|-------------|-------------------------|
| B300 SXM6 | 2.79 | 1.12M | 96.8 milyar neurons |
| H200 80GB | 2.48 | 990K | 85.6 milyar neurons |
| H100 80GB | 1.23 | 493K | 42.6 milyar neurons |
| RTX 5090 32GB | 0.18-0.22 | 70K-89K | 6-7.7 milyar neurons |
| RTX 4090 24GB | 0.20-0.21 | 80K-82K | 7 milyar neurons |
| RTX 5080 16GB | <0.01 | 194 | 16.7 milyon (pratik sıfır) |
| RTX 4070 12GB | <0.01 | 161 | 13.9 milyon (pratik sıfır) |

**Kritik gözlemler:**

- Datacenter kartları (B300, H200) toplam kapasitenin büyük bölümünü kapsıyor
- Tüketici kartları (RTX 4090/5090) datacenter'lardan **10-12x daha düşük** kalibrasyon alıyor
- 16 GB ve altı kartlar pratik olarak **sıfır** CAP alıyor — pack'in Qwen3-8B modelini yükleyemediği için
- Voucher kazanım sistemi henüz aktive edilmedi (2 hafta sonra planlanıyor), gerçek airdrop payı bugünden belli değil
- Mainnet FLOP fiyatı henüz piyasada yok, mining geliri $ cinsinden hesaplanamıyor

**Karar verme matrisi:**

- RTX 4090 ile 90 gün mining: ~$810 harcama → H100'ün 1/5'i kapasite → airdrop payı belirsiz
- **Sonuç:** Mevcut piyasa koşullarında tüketici kartlarıyla mining'in getirisi düşük görünüyor. Datacenter kartları dışındaki operatörler için ekonomik pozitifte olmak voucher sistemi aktive olduktan sonra belli olacak. Pay oranı çok sayıda operatör arasında dağılacak.

Bu kılavuz yine de teknik kurulumu birebir anlatır. Yatırım kararı, voucher sistemi ve mainnet fiyat beklentisine dayalıdır.

---

## 1. Donanım Gereksinimi

### Resmi gereksinim (pack README)

> *"One NVIDIA GPU with at least 23,774 MiB as `nvidia-smi --query-gpu=memory.total --format=csv` reports it. The pack's model, Qwen3-8B, needs 15.27 GiB of weights plus KV cache for its 40,960-token context, at GPU_MEMORY_UTILIZATION 0.9. A 16 GB or 20 GB card cannot load it."*

### Kart seçim tablosu

| Kart | VRAM | Pack ile uyumu | Vast.ai saatlik | Aylık (24/7) |
|------|------|----------------|-----------------|--------------|
| RTX 5060 Ti / 5070 / 4070 | 12 GB | ❌ Model yüklenmiyor | - | - |
| RTX 4080 / 5070 Ti / 5080 | 16 GB | ❌ README: "cannot load" | - | - |
| RTX A4500 | 20 GB | ❌ README: "cannot load" | - | - |
| **RTX 3090** | **24 GB** | **✅ Minimum uygun** | **$0.20-0.35** | **$145-250** |
| RTX 4090 | 24 GB | ✅ Daha hızlı | $0.35-0.60 | $255-430 |
| RTX A5000 | 24 GB | ✅ Workstation-grade | $0.25-0.45 | $180-325 |
| RTX 5090 | 32 GB | ✅ Marj var | $0.60-1.00 | $430-720 |
| RTX A6000 | 48 GB | ✅ Gelecek modeller için | $0.50-0.80 | $360-575 |
| H100 80GB | 80 GB | ✅ Datacenter tier | $1.50-3.00 | $1080-2160 |

### Diğer donanım

- **CPU:** 8+ vCPU
- **RAM:** 32 GB önerilen
- **Disk:** 150 GB+ SSD (pack + model + volumes + logs)
- **Ağ:** Stabil bağlantı, direct public IPv4 veya cloudflared tunnel desteği
- **OS:** Ubuntu 22.04 veya 24.04

---

## 2. Public Endpoint — Named Cloudflare Tunnel

### Neden quick tunnel değil

Pack README açıkça yasaklıyor:

> *"Never use a quick tunnel whose hostname changes on restart."*

Quick tunnel URL'i her restart'ta değişir. Sponsor'un ve gateway'in sabit bir hostname bulması gerekir. Çözüm: **Named Cloudflare Tunnel**.

### Gereksinimler

- Ücretsiz Cloudflare hesabı — `dash.cloudflare.com/sign-up`
- Cloudflare DNS yönetiminde bir domain — yıllık $1.50-$30 arası
- `cloudflared` CLI (instance'a kurulacak)

### Domain hazırlığı

Aşağıdaki iki yoldan birini seç:

**A) Cloudflare Registrar'dan doğrudan al**
- Cloudflare dashboard → Domain Registration → Register Domains
- `.xyz` ~$8-10, `.com` ~$10, `.site` ~$5
- Domain otomatik Cloudflare'de aktif, nameserver değişikliği yok

**B) Başka registrar'dan (Namecheap vb.) al + Cloudflare'e bağla**
- Registrar'da domain satın al
- Cloudflare dashboard → Add a site → domain gir → Free plan seç
- Cloudflare 2 nameserver verir, registrar'da nameserver'ları bu değerlerle değiştir
- 15 dakika - 2 saat içinde aktif olur

İki durumda da sonuç aynı: Cloudflare'de "Active" statüsünde bir domain.

### Named tunnel kurulumu

Instance'a SSH ile bağlan, root olarak çalıştır:

```sh
# cloudflared kurulumu
wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
dpkg -i cloudflared-linux-amd64.deb

# Cloudflare hesabına login (browser açılacak)
cloudflared tunnel login

# Tunnel oluştur
cloudflared tunnel create flop-miner

# Çıktıda credentials dosyası yolu ve tunnel UUID verilir, not et
# Örn: Tunnel credentials written to /root/.cloudflared/<UUID>.json

# DNS kaydı oluştur (subdomain seç)
cloudflared tunnel route dns flop-miner flop-miner.senin-domain.com

# Config dosyası
mkdir -p /etc/cloudflared
cat > /etc/cloudflared/config.yml <<EOF
tunnel: flop-miner
credentials-file: /root/.cloudflared/<UUID>.json

ingress:
  - hostname: flop-miner.senin-domain.com
    service: http://127.0.0.1:8645
  - service: http_status:404
EOF

# Systemd service olarak kur
cloudflared service install
systemctl enable cloudflared
systemctl start cloudflared

# Durum kontrolü
systemctl status cloudflared
```

Bundan sonra `https://flop-miner.senin-domain.com` sabit hostname'in olacak. Pack'teki Caddy sidecar'ı yerine bu tunnel TLS termine edecek.

---

## 3. Vast.ai'den GPU Kiralama

### Hesap hazırlığı

1. `vast.ai`'ye kaydol
2. Credit Cards sekmesinden min $30-50 bakiye yükle
3. Account → SSH key ekle (yerel makinenden ürettiğin public key)

### Arama filtreleri

Search sekmesinde:

| Filtre | Değer |
|--------|-------|
| GPU model | RTX 3090 / 4090 / A5000 / 5090 / A6000 |
| Min CPU RAM | 32 GB |
| Min Disk Space | 150 GB |
| Reliability | > 98% |
| DLPerf | yüksek |
| Verified | ✅ |
| Instance type | On-demand |
| Template etiketi | "VM" (Docker-in-Docker değil) |

### Instance başlatma

1. Uygun kartı seç → Rent
2. **Image:** Ubuntu 24.04 tabanlı verified image veya `nvidia/cuda:12.6.0-runtime-ubuntu24.04`
3. **Docker Options:** boş bırak (named tunnel kullanıldığı için port forward gereksiz)
4. **Disk:** 150-200 GB
5. Launch → 1-2 dakikada SSH bilgisi ekranda

### Bağlanma

Instance detayından **Connect** → Direct SSH:

```sh
ssh -p <VAST_PORT> root@<PUBLIC_IP>
```

İlk login'de `yes` tuşla.

---

## 4. Instance Hazırlığı

### 1. GPU doğrulama

```sh
nvidia-smi --query-gpu=name,memory.total,memory.free,driver_version,compute_cap --format=csv
```

`memory.total >= 23774 MiB` olmalı. Değilse instance'ı destroy et, başka host seç.

### 2. Docker + NVIDIA Container Toolkit

```sh
# Docker kurulu değilse
curl -fsSL https://get.docker.com | sh

# NVIDIA Container Toolkit
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

apt update
apt install -y nvidia-container-toolkit jq curl openssl wget git

nvidia-ctk runtime configure --runtime=docker
systemctl restart docker
```

### 3. GPU + Docker testi

```sh
docker run --rm --gpus all nvidia/cuda:12.6.0-base-ubuntu24.04 nvidia-smi
docker info | grep -i nvidia
```

Container'dan GPU görünmeli ve `docker info` çıktısında NVIDIA satırı olmalı.

---

## 5. Sponsor Durum Kontrolü

Pack kurmadan önce sponsor durumunu sorgula:

```sh
curl -s https://faucet.flop.network/limits | jq '.sponsor.miner'
```

Okuma anahtarı:

- `automatic.open: true` → Otomatik yol açık, GitHub issue gerekmez, doğrudan `./sponsor.sh`
- `automatic.open: false` + `uncalibrated: X/X` → Kuyruk dolu, manuel allowlist lazım
- `status: "closed"` → Yeni miner kabulü durmuş

### Örnek çıktı yorumu

```json
{
  "status": "automatic_full",
  "capacity": { "used": 521, "max": 1408, "active": 505 },
  "dailyNewSponsorships": { "used": 522, "limit": 1200 },
  "automatic": { "open": false, "uncalibrated": 100, "max": 100 }
}
```

Bu durumda `automatic.open: false` → manuel allowlist başvurusu gerekli (Bölüm 6).

---

## 6. Sponsor Allowlist Başvurusu (sadece auto kapalıysa)

Automatic sponsorship açıksa bu bölümü atla, doğrudan pack kurulumuna geç (Bölüm 7).

### Hazırla

- Miner SS58 adresi (Bölüm 8'de oluşturulacak)
- Team ID / takma ad
- Public endpoint (`https://flop-miner.senin-domain.com`)
- GPU detayları (`nvidia-smi` çıktısı)

### Issue açma

1. `https://github.com/flop-labs/network/issues/new` → "Access request" template
2. **Request:** testnet miner sponsor allowlist entry
3. **Network:** testnet
4. **Title:** `access: testnet miner sponsor allowlist entry — <team>, 1x <GPU> <VRAM>GB`

**Public identifiers alanına:**
```
- Team / operator: <takma-ad>
- Dedicated Testnet miner SS58: <ss58-adres>
- Public endpoint: https://<named-tunnel-host>
```

**Details alanına:**
```
GPU: 1x NVIDIA <model> (<VRAM> MiB, <compute capability>)
Host: <platform> VM, Ubuntu 24.04 + Docker + NVIDIA Container Toolkit
Driver <versiyon>, CUDA <versiyon>

Reason for requesting manual sponsorship:
Automatic sponsor lane is currently full. faucet.flop.network/limits reports:
  sponsor.miner.automatic.open: false
  sponsor.miner.automatic.uncalibrated: 100/100

Connectivity:
Named Cloudflare tunnel (cloudflared → 127.0.0.1:8645) with a fixed hostname.

Target model:
Qwen3-8B as per the Testnet pack policy.

Key management:
Miner key generated offline via the pack's CLI image, seed in encrypted storage only.
```

### Dikkat

- Seed phrase, keystore, private key, `.env` içeriği, bearer token **asla** issue'ya yapıştırılmaz
- Sadece public bilgiler (SS58, hostname, GPU model)
- Bir operatör bir network için tek issue — ikinci açma, mevcut olanı yorumla güncelle

### Onay

`sv` (FLOP Labs maintainer) onaylarsa "Approved for FLOP Testnet miner sponsorship. On the sponsor allowlist as a miner account: `<ss58>`" diye yorum atar. Birkaç saat - birkaç gün sürebilir.

---

## 7. Pack İndir ve Doğrula

Testnet miner pack URL'i:
```
https://flop.network/releases/cli/miner-pack-testnet-20261126/README.md
```

### Pack tarball'ı indir

```sh
mkdir -p /opt/flop-miner
cd /opt/flop-miner

# README oku
curl -s https://flop.network/releases/cli/miner-pack-testnet-20261126/README.md > /tmp/pack-readme.md
less /tmp/pack-readme.md
```

README'de belirtilen tarball URL'i ve SHA-256 hash'ini al. Download ve doğrulama:

```sh
# Pack URL'i README'den al
# wget <tarball-url>

# SHA-256 doğrulama ZORUNLU
# sha256sum flop-miner-pack-*.tar.gz
# README'deki değerle karşılaştır — eşleşmezse dosyayı sil

# Çıkart
tar xzf flop-miner-pack-*.tar.gz -C /opt/flop-miner --strip-components=1
cd /opt/flop-miner

# CLI image referansını çıkar
CLI="$(sed -n 's/^FLOP_CLI=//p' miner.env.example)"
echo "CLI image: $CLI"
```

---

## 8. Miner Account Oluşturma (Offline)

Pack README'nin verdiği komut dizisi:

```sh
cd /opt/flop-miner

# Miner key'i offline üret
(umask 077; docker run --rm --network none "$CLI" --offline keys generate --type sr25519 --name flop-miner --show-secret --json > miner-key.json)

# Mnemonic'i ayır
(umask 077; jq -r .mnemonic miner-key.json > signer)

# Key'i parolayla import et
read -rs FLOP_KEY_PASSWORD; export FLOP_KEY_PASSWORD; export MINER_SECRET="$(cat signer)"
docker run --rm --network none -e MINER_SECRET -e FLOP_KEY_PASSWORD -v /opt/flop-miner:/work "$CLI" --offline keys import --type sr25519 --secret-env MINER_SECRET --out /work/miner.json --password-env FLOP_KEY_PASSWORD
unset MINER_SECRET

# Adresi yazdır (public, paylaşılabilir)
echo "miner address: $(jq -r .address miner-key.json)"
```

### Kritik güvenlik

- `miner-key.json` ve `signer` dosyalarını offline yedekle (şifreli depolama, encrypted password manager)
- Pack README: *"never send it, the signer file or the phrase to anyone, including FLOP"*
- Seed mnemonic kaybolursa SS58 kaybolur, allowlist entry işe yaramaz

---

## 9. Sponsor.sh ile Chain'e Kayıt

### Automatic sponsor açıksa

```sh
cd /opt/flop-miner
./sponsor.sh
```

### Allowlist entry ile

Allowlist'tesin ve yukarıdaki komut aynı şekilde çalışır — sponsor cap bypass olur.

### Operator grant ile

```sh
GRANT_FILE=/opt/flop-miner/grant.json ./sponsor.sh
```

### Başarı kontrolü

Miner chain'e register oldu. Flopscan'da kontrol:
```
https://testnet.flopscan.io/account/<miner-ss58>
```

Block finalization için birkaç dakika bekleyebilirsin.

---

## 10. decode-policy.sh ve Model Fetch

```sh
./decode-policy.sh miner.env
```

Bu komut `miner.env.example` → `miner.env` kopyalayıp image tag'leri günceller.

### Model fetch

İlk compose up model-fetch servisini otomatik çalıştırır. Qwen3-8B ~15 GiB — indirme bağlantı hızına bağlı 10-30 dakika sürebilir.

### Named tunnel kullanıyorsan compose ayarı

Pack README satır 44-45: *"leave `docker-compose.tls.yml` out below"*

Named tunnel kullanıyorsan `docker-compose.tls.yml` dahil etme. Caddy'ye gerek yok, tunnel TLS'i termine ediyor.

---

## 11. Docker Compose Up

```sh
cd /opt/flop-miner
C="docker compose -f docker-compose.yml"

$C pull     # Image'ları çek
$C up -d    # Arka planda başlat
$C ps       # Container durumları
```

Container'lar:
- `miner-worker` — vLLM backend, model serve
- `miner-cli` — chain ile iletişim

Hepsi `Up (healthy)` olmalı.

### Log takibi

```sh
$C logs -f miner-worker | grep -i 'calibration\|healthy\|error'
```

İlk calibration 30-60 dakika sürebilir (GPU benchmark).

---

## 12. Self-check ve Kalibrasyon

```sh
sudo ./self-check.sh
```

Doğrulanır:
- Chain'e register olmuş mu
- Genesis hash eşleşiyor mu (`0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`)
- Miner GPU declare etmiş mi
- Public endpoint reachable mı
- Model backend çalışıyor mu

Sorun yoksa calibration mailbox'ından (`https://mailbox.testnet.flop.network`) iş alıp işlemeye başlar.

### Manuel GPU declare

Worker log'unda `[gpu] declared` satırı yoksa:

```sh
$C run --rm miner-cli declare-gpu
```

---

## 13. Günlük Operasyon

### Durum kontrolü

```sh
$C ps
$C logs --tail 50 miner-worker
curl -s https://faucet.flop.network/limits | jq '.sponsor.miner.capacity'
```

### Kazanç izleme

```sh
echo "https://testnet.flopscan.io/account/$(jq -r .address /opt/flop-miner/miner-key.json)"
```

Flopscan sayfasında:
- Kalibrasyon H100E değeri
- CAP (G_N/S)
- "On gateway" vs "Online" statüsü
- Son iş zamanı

### Image güncellemeleri

`:stable` tag hareketli. Yeni versiyon çıktığında:

```sh
$C pull
$C up -d
```

---

## 14. Güvenlik Notları

Named tunnel bir kez ayağa kalkınca Cloudflare üzerinden HTTPS olarak bir hostname'e açılmış durumdasın. Bu hostname'e dışarıdan bağlanan herkes, tunnel'ın yönlendirdiği local porttaki servisin tüm içeriğine erişebilir. Birkaç kurala dikkat et:

### Tunnel sadece miner'a dönmeli

Config dosyasında (`/etc/cloudflared/config.yml`):

```yaml
ingress:
  - hostname: flop-miner.senin-domain.com
    service: http://127.0.0.1:8645
  - service: http_status:404
```

İlk kural sadece `8645` portuna yönlendiriyor (miner worker'ın kullandığı port). İkinci "catch-all" kural geri kalan her şeye 404 döndürüyor. Başka bir port ya da dizin **eklemeyin** — gerekmiyorsa.

### Asla kullanıcı dizinlerinde HTTP server çalıştırma

Test amaçlı veya "miner hazır" sayfası göstermek için local HTTP server başlatmak gerekiyorsa, **mutlaka izole bir dizinde** çalıştır:

```sh
# YANLIŞ: python http.server /root veya /home gibi dizinlerde dönerse
# .ssh/ (SSH private key'ler), .bash_history, .env dosyaları
# tunnel üzerinden dışarıya sızar
cd /root && python3 -m http.server 80   # ❌ ASLA

# DOĞRU: sadece gösterilecek içeriği olan boş bir dizin
mkdir -p /opt/flop-public
echo "<h1>FLOP Miner</h1>" > /opt/flop-public/index.html
cd /opt/flop-public && python3 -m http.server 80   # ✅
```

`python3 -m http.server` bulunduğu dizini olduğu gibi serve eder, dizin listesi dahil tüm dosyaları gösterir. Default directory listing aktif, hiçbir auth yok.

### Tunnel aktifken kontrol et

Tunnel URL'ini **kendi tarayıcından** (ideal olarak gizli pencerede) ziyaret et:

```
https://flop-miner.senin-domain.com/
https://flop-miner.senin-domain.com/.bash_history
https://flop-miner.senin-domain.com/.ssh/
```

İlki beklenen yanıtı (miner endpoint veya 404), diğerleri **404 Not Found** dönmelidir. Eğer bir listeleme veya dosya içeriği dönüyorsa, tunnel'ın hedefi yanlış konfigüre edilmiş demektir.

### İstenmeyen portlar kapalı kalmalı

Pack README açıkça diyor: *"Open nothing else: the session port 8645 and the model backend stay on loopback."* Yani:

- 8645 yalnız loopback (127.0.0.1) dinler
- Tunnel sadece bu portu dışarı taşır
- Başka bir dış port açılmaz (SSH zaten Vast.ai port mapping ile hallolur)

### SSH key hijyeni

- `authorized_keys` dosyasında sadece **senin kendi public key'in** olmalı
- Instance destroy etmeden önce:
  ```sh
  cat /root/.ssh/authorized_keys
  ```
  ile içindeki key'leri gör, yabancı bir giriş varsa sunucuyu güvenli kabul etme
- Vast.ai template'leri genelde temiz başlar, ama kontrol şart

### Kontrol komutları

Instance'ta ne dinliyor:

```sh
ss -tlnp
```

Beklenen çıktı:
- `127.0.0.1:8645` (miner worker, loopback)
- `127.0.0.1:20241` ve `127.0.0.1:20242` (cloudflared metrics, loopback)
- `0.0.0.0:22` (SSH)

Başka bir `0.0.0.0:X` veya yabancı process görürsen incele.

### Miner key dosyaları

- `miner-key.json`, `signer`, `miner.json` dosyaları **sadece** `/opt/flop-miner/` içinde olmalı
- `chmod 600` ile sahibi dışında kimse okuyamamalı
- Yedeği yerel makinene aldıktan sonra sunucudaki kopyayı pack normal akışında kullanır, taşımak için ek erişime gerek yok
- `.bash_history` içine mnemonic / seed veya base64 çıktılarını yapıştırma — history düz text olarak saklanır

---

## 15. Troubleshooting

| Belirti | Sebep | Çözüm |
|---------|-------|-------|
| `cannot load model` | VRAM yetmez | 24 GB+ karta geç |
| `CUDA out of memory` | VRAM yetmez / context büyük | `GPU_MEMORY_UTILIZATION` düşür veya daha büyük kart |
| `sponsor returned 429` | Automatic cap full | Allowlist başvuru |
| `sponsor returned 403` | Allowlist'te değil | Issue'da SS58 doğru mu kontrol, yeniden gönder |
| Named tunnel 502 | Miner worker ayakta değil | `$C ps` + `$C logs` |
| `genesis hash mismatch` | Chain reset veya yanlış network | Pack yeniden indir |
| Calibration tamamlanmıyor | GPU benchmark fail | `nvidia-smi`, `docker info \| grep nvidia` |
| Flopscan'da account yok | Register başarısız | `sponsor.sh` çıktısını incele |
| `Discovered new external address wrong` | Tunnel hostname yanlış | Cloudflare DNS kontrol |
| Worker calibrated ama "Online" (gateway değil) | Düşük öncelik veya yeni | Birkaç saat bekle, sürekli up tut |

### Debug log

```sh
sed -i 's/^RUST_LOG=.*/RUST_LOG=debug/' miner.env
$C restart miner-worker

# Sorun bitince kapat
sed -i 's/^RUST_LOG=.*/RUST_LOG=info/' miner.env
$C restart miner-worker
```

---

## 16. Miner Key Yedekleme ve Geri Yükleme

### Yedekleme

```sh
cd /opt/flop-miner

# Yerel kopya
cp miner-key.json ~/miner-key-backup.json
cp signer ~/signer-backup
chmod 600 ~/miner-key-backup.json ~/signer-backup

# Hex, base64, sha256 — password manager için üç farklı format
echo "=== miner-key.json ==="
cat ~/miner-key-backup.json
echo "=== mnemonic ==="
cat ~/signer-backup
echo "=== sha256 ==="
sha256sum ~/miner-key-backup.json ~/signer-backup
```

Yerel makineye indir:

```sh
# Kendi bilgisayarında, SSH dışında
scp -P <VAST_PORT> root@<IP>:~/miner-key-backup.json ~/flop-miner-key.json
scp -P <VAST_PORT> root@<IP>:~/signer-backup ~/flop-signer
```

Password manager'a üç kayıt:
1. miner-key.json içeriği (JSON)
2. Mnemonic (12-24 kelime)
3. SHA-256 hash (doğrulama için)

### Geri yükleme

Yeni sunucuda:

```sh
mkdir -p /opt/flop-miner
cp ~/miner-key-backup.json /opt/flop-miner/miner-key.json
cp ~/signer-backup /opt/flop-miner/signer
chmod 600 /opt/flop-miner/*

cd /opt/flop-miner
./sponsor.sh
```

Aynı SS58, aynı account, chain'de kaldığın yerden.

### Güvenlik

- Seed/mnemonic/private key'i **asla** issue, Discord, chat'e yapıştırma
- Sadece password manager + şifreli USB
- Instance destroy etmeden önce yedeği yerel makinede olduğunu teyit

---

## 17. Instance Yönetimi

### Geçici durdurma

```sh
cd /opt/flop-miner
docker compose down
```

Container'lar durur, volume kalır, instance ücret ödüyor olmayı sürdürür.

### Vast.ai Stop / Destroy

- **Stop:** Disk için saatlik ücret devam eder, hızla restart edilebilir
- **Destroy:** Sıfır ücret, disk gider — miner key yedeğin varsa yeni instance'ta geri yüklenir

### 90 günlük kampanya için öneri

- Sürekli `up -d` — uptime calibration ve voucher için önemli
- Image güncellemelerini takip et (`$C pull` haftalık)
- Vast.ai host'un reliability düşerse başka host'a taşı

---

## 18. Resmi Kaynaklar

| Kaynak | URL |
|--------|-----|
| Testnet miner pack | `https://flop.network/releases/cli/miner-pack-testnet-20261126/README.md` |
| Testnet FAQ | `https://docs.flop.network/docs/testnet-and-timeline` |
| Faucet limits | `https://faucet.flop.network/limits` |
| Public RPC | `wss://testnet.flop.network` |
| Calibration mailbox | `https://mailbox.testnet.flop.network` |
| Sponsor endpoint | `https://faucet.flop.network/sponsor/miner` |
| Flopscan miner listesi | `https://testnet.flopscan.io/miner` |
| GitHub issues | `https://github.com/flop-labs/network/issues` |
| Genesis hash | `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800` |
| Upgrade manual | `https://docs.flop.network/docs/upgrade` |

---

## Sonsöz

Bu kılavuz pack README ve canlı testnet verilerine dayanır. Komutlar ve beklenen çıktılar resmi kaynaklardan derlenmiştir. Her kurulumda son güncel pack README'yi tekrar okumak önerilir — image versiyonları ve policy ayarları değişebilir.

Mevcut piyasa koşullarında yatırım kararını vermeden önce:
- Vast.ai'de GPU saatlik fiyatını teyit et
- Flopscan'da benzer kartların güncel CAP değerini incele
- faucet.flop.network/limits ile sponsor durumunu kontrol et
- Pack README'yi (indirme linkindeki en güncel versiyon) baştan sona oku

Soru veya düzeltme için repo'ya issue aç.
