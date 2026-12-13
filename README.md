# Robotex Warrior Core

![Robotex Warrior Core Banner](docs/banner.png)

<div align="center">

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PR'lara Açık](https://img.shields.io/badge/PR'lara-açık-brightgreen.svg)](http://makeapullrequest.com)
[![Geliştirici](https://img.shields.io/badge/geliştirici-Bahattin%20Yunus%20Çetin-blue)](https://github.com/bahattinyunus)

**Rekabetçi Robotik İçin Gelişmiş Otonom Kontrol Sistemi**

[Vizyon](#vizyon-otonom-ustunlugun-felsefesi) • [Misyon](#misyon-sampiyonun-beynini-tasarlamak) • [Mimari](#teknik-mimari-spda-yasam-dongusu) • [Başlangıç](#baslangic-otonom-yolculuga-atilim) • [Katkıda Bulunma](#katkida-bulunma-warrior-topluluguna-katilin)

</div>

---

## 🔮 Vizyon: Otonom Üstünlüğün Felsefesi

**Robotex Warrior Core**'un arkasındaki vizyon, basit mekanik otomasyonun çok ötesine geçer; bu, bir "Otonom Üstünlük" (Autonomous Supremacy) durumuna ulaşma çabasıdır. Rekabetçi robotiğin insan tepki süreleriyle değil, algoritmik karar vermenin zarafeti ve hızıyla tanımlandığı bir gelecek hayal ediyoruz. Bu paradigmada, bir robot artık sadece bir senaryoyu takip eden bir makine değil; karmaşık, yüksek riskli ortamlarda en ince insan sezgisine rakip olacak bir hassasiyet ve stratejik öngörüyle gezinebilen dinamik bir varlıktır. Amacımız, modern robotik araştırmalarının sürekli değişen zorluklarına uyum sağlayacak kadar esnek kalırken, rekabetin kaosuna dayanacak gerekli sağlamlığı sağlayan, otonom kontrol için nihai altın standart olarak hizmet edecek bir çekirdek mimari inşa etmektir. Gerçek zamanlı algılama ve eyleme geçme sınırlarını zorlayarak, yeni nesil mühendislerin robotiğe sadece bir dizi ayrı sorun olarak değil, kod, fizik ve zekanın birleştiği bir senfoni olarak bakmalarını sağlamayı hedefliyoruz.

## 🚀 Misyon: Şampiyonun Beynini Tasarlamak

Misyonumuz, otonom yarışmacılar için en güvenilir ve yüksek performanslı "beyni" tasarlamaya adanmış bir taahhüttür. Bu misyon üç temel sütun üzerine inşa edilmiştir: **Tavizsiz Performans**, **Radikal Modülerlik** ve **Evrensel Erişilebilirlik**.

1.  **Tavizsiz Performans:** Gecikme sürelerinin azaltılmasına ve bilgi işlem kaynaklarının optimizasyonuna odaklanıyoruz. "Algılamadan Eyleme" (Perception-to-Actuation) hattında kazanılan her mikrosaniye, rekabetin kızıştığı anlarda kazanılan bir saniyedir. Çekirdeğin yoğun sensör yükleri altında bile yanıt vermeye devam etmesini sağlamak için gelişmiş düşük seviyeli optimizasyonlar ve yüksek eşzamanlılık (concurrency) kalıpları kullanıyoruz.
2.  **Radikal Modülerlik:** En iyi sistemlerin yüksek performanslı motorlar gibi inşa edilmesi gerektiğine inanıyoruz; her parça değiştirilebilir ve bağımsız olarak test edilebilir olmalıdır. Algılama, algı, planlama ve kontrol arasında katı bir mimari ayrım uygulayarak, geliştiricilerin sistemin geri kalanını sarsmadan tüm algoritmaları (örneğin, geleneksel bir PID kontrolcüden Model Öngörülü Kontrol stratejisine geçmek) değiştirmelerine olanak tanıyoruz.
3.  **Evrensel Erişilebilirlik:** Çekirdek karmaşık matematik ve ileri yazılım mühendisliği üzerine inşa edilmiş olsa da, misyonumuz bu teknolojinin demokratikleşmesini de kapsar. Herhangi bir geliştiricinin kendi şampiyon robotlarını inşa etmek için bu çerçevenin gücünden yararlanabilmesini sağlamak amacıyla kapsamlı belgeler, net API'ler ve yapılandırılmış şablonlar sunuyoruz. Biz sadece kod değil, gelecek nesil inovasyoncular için araçlar inşa ediyoruz.

## 🏗️ Teknik Mimari: SPDA Yaşam Döngüsü

**Robotex Warrior Core**, yüksek frekanslı yürütme ve yüksek doğrulukta çıktı için tasarlanmış sofistike bir kapalı devre kontrol modeli olan **Sensing-Perception-Decision-Actuation (SPDA)** yaşam döngüsünü takip eder. Genellikle sıkı etkileşimden zarar gören standart robotik frameworklerinin aksine, mimarimiz verilerin sistem içinde temiz, değişmez (immutable) bir akış halinde iletilmesini sağlayarak sensör girişlerinin paralel işlenmesini ve deterministik karar vermeyi mümkün kılar.

```mermaid
graph TD
    subgraph Sensing ["👁️ Algılama Katmanı: Yüksek Doğrulukta Giriş"]
        Lidar[LIDAR: Nokta Bulutu İşleme]
        Cam[Vizyon: Çok Spektrumlu Kamera Akışı]
        IMU[IMU/Odom: 9 Eksenli Kinetik Veri]
        Lidar --> Fusion
        Cam --> Fusion
        IMU --> Fusion
    end

    subgraph Perception ["🧠 Algı Katmanı: Bağlamsal Farkındalık"]
        Fusion[Sensör Füzyonu: EKF / Unscented Kalman Filtresi]
        Map[Haritalama: SLAM / Gerçek Zamanlı Uzamsal Farkındalık]
        Loc[Lokalizasyon: Olasılıksal Durum Kestirimi]
        Fusion --> Map
        Fusion --> Loc
    end

    subgraph Decision ["🤔 Karar Katmanı: Stratejik Zeka"]
        Global[Global Planlayıcı: A* / Dijkstra Stratejik Rotalama]
        Local[Yerel Planlayıcı: Dinamik Pencere Yaklaşımı / MPC]
        Behavior[Davranış Motoru: Sonlu Durum Makineleri / Davranış Ağaçları]
        Map --> Global
        Loc --> Local
        Global --> Local
        Behavior --> Global
    end

    subgraph Actuation ["⚡ Eylem Katmanı: Hassas Yürütme"]
        PID[PID: Yüksek Frekanslı Hata Düzeltme]
        MPC[MPC: Öngörülü Kısıt Optimizasyonu]
        Motor[Motor Sürücüleri: Donanım Seviyesi PWM / CAN-bus]
        Local --> MPC
        MPC --> PID
        PID --> Motor
    end

    style Sensing fill:#1a1a1a,stroke:#00d4ff,stroke-width:3px,color:#fff
    style Perception fill:#1a1a1a,stroke:#d600ff,stroke-width:3px,color:#fff
    style Decision fill:#1a1a1a,stroke:#00ff9d,stroke-width:3px,color:#fff
    style Actuation fill:#1a1a1a,stroke:#ff0055,stroke-width:3px,color:#fff
```

### Katman Detayları
*   **Algılama Katmanı (Sensing Layer):** Fiziksel dünya ile arayüzdür. LIDAR, derinlik kameraları ve yüksek frekanslı IMU'lardan gelen verileri sindirmek için yüksek verimli tamponlar kullanıyoruz. Buradaki amaç, ham veri doğruluğu ve minimum alım gecikmesidir.
*   **Algı Katmanı (Perception Layer):** Ham veriler anlamlı bir dünya modeline dönüştürülür. Gelişmiş Sensör Füzyon teknikleri (Genişletilmiş Kalman Filtreleri gibi) kullanarak, gürültülü sensör verilerini robotun pozu ve çevresi hakkında tekil, yüksek güvenli bir tahminde birleştiriyoruz.
*   **Karar Katmanı (Decision Layer):** Stratejinin doğduğu yerdir. Davranış Motoru, mevcut durumu görev hedeflerine göre değerlendirirken, Global ve Yerel Planlayıcılar hızı güvenlik ve engelden kaçınma ile dengeleyerek optimal yörüngeyi hesaplar.
*   **Eylem Katmanı (Actuation Layer):** Soyut hareket komutları fiziksel voltajlara dönüştürülür. Üst seviye MPC'nin çok adımlı tahminleri yönettiği ve düşük seviyeli PID döngülerinin milisaniye altı motor düzeltmelerini gerçekleştirdiği bir kontrol hiyerarşisi uyguluyoruz.

## 📂 Proje Yapısı: Modüler Bir Temel

Bu deponun organizasyonu, netlik ve profesyonel düzeyde yazılım mühendisliğine olan bağlılığımızı yansıtır. Her dizin, büyük ölçekli robotik projeleri için endüstri standartlarına bağlı kalarak belirli bir amaçla tasarlanmıştır.

```bash
robotex_warrior_core/
├── src/            # Çekirdek Mantığı: SPDA katmanlarını uygulayan C++ kaynak dosyaları.
├── include/        # Genel API: Kütüphane entegrasyonu ve kalıtım için başlık dosyaları.
├── docs/           # Bilgi Bankası: Detaylı teknik özellikler, tasarım varlıkları ve kılavuzlar.
├── scripts/        # DevOps: CI/CD, derleme otomasyonu ve kurulum için Python ve Bash betikleri.
├── tests/          # Kalite Güvencesi: Birim testleri, entegrasyon testleri ve simülasyon betikleri.
├── LICENSE         # Hukuki: Bu yazılımın kullanımını ve dağıtımını düzenleyen MIT lisansı.
├── README.md       # Giriş Noktası: Genel bakış sağlayan ana döküman.
└── .gitignore      # VCS Kontrolü: Depoyu temiz tutmak için ROS/C++ ortamları için optimize edilmiştir.
```

## 🧑‍💻 Geliştirici Bilgileri: Makinenin Arkasındaki Mimar

**Robotex Warrior Core**, robotik tutkusunun ve mühendislik mükemmelliği arayışının bir ürünüdür. Donanım ve üst düzey yazılımın yakınsamasına adanmış bir teknoloji uzmanı tarafından tasarlanmış ve bakımı yapılmaktadır.

### **Bahattin Yunus Çetin**
*   **Rol:** IT Architect & Baş Otonom Sistemler Mühendisi
*   **Profil:** Trabzon, Of merkezli, mühendislik alanında ileri çalışmalar yürüten bir inovasyoncu. Bahattin'in çalışmaları, IT mimarisi ile gerçek dünya robotiğinin kesişimine odaklanmakta; düşük gecikmeli kontrol sistemleri ve AI odaklı uzamsal farkındalık üzerine uzmanlaşmaktadır.
*   **Tasarım Felsefesi:** "Kod, kontrol ettiği mekanik sistemler kadar zarif olmalıdır. Gerçek ustalık, dijital ve fiziksel dünyalar arasındaki bariyer yok olduğunda bulunur."
*   **Profiller:**
    *   [GitHub: bahattinyunus](https://github.com/bahattinyunus) - Açık kaynaklı robotik ve yapay zeka alanındaki en son gelişmeleri keşfediyor.
    *   [LinkedIn](https://www.linkedin.com/in/bahattinyunus/) - Profesyonel işbirlikleri ve sektörel içgörüler.

## 💻 Başlangıç: Otonom Yolculuğa Atılım

Geleceği inşa etmeye hazır mısınız? **Robotex Warrior Core**'u robotik platformunuza entegre etmek için bu adımları izleyin. Bu çerçeve platformlar arası tasarlanmıştır ancak gerçek zamanlı çekirdek optimizasyonlarına sahip Linux tabanlı ortamlarda en yüksek performansı gösterir.

### Önkoşullar: Modern Bir Robotistin Araç Çantası
*   **Derleme Araçları:** Modern dil özellikleri ve güvenliği için C++17 veya üstü (GCC 9+ veya Clang 10+ önerilir).
*   **Yapılandırma Sistemi:** Standart ve taşınabilir bir derleme ortamı için CMake 3.10+.
*   **Ara Katman (Middleware):** Çok düğümlü sistemler için önerilen iletişim katmanı ROS 2'dir (Humble Hawksbill veya Iron Irwini).
*   **Donanım:** ARM tabanlı SBC'ler (Jetson/Raspberry Pi) ve yüksek performanslı x86 dizüstü bilgisayarlar için optimize edilmiştir.

### Detaylı Kurulum ve Derleme

1.  **Ortamı Hazırlayın:**
    Sisteminizin güncel olduğundan ve gerekli derleme bileşenlerini içerdiğinden emin olun.
    ```bash
    git clone https://github.com/bahattinyunus/robotex_warrior_core.git
    cd robotex_warrior_core
    ```

2.  **Mimari Derleme:**
    Kaynak ağacını temiz tutmak için "out-of-source" derleme modelini kullanıyoruz. Bu, farklı yapılandırmaların (Debug vs. Release) birbirine karışmadan oluşturulmasını sağlar.
    ```bash
    mkdir build && cd build
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make -j$(nproc)
    ```

3.  **Dağıtım:**
    Derleme tamamlandıktan sonra çekirdek kütüphanesine bağlanabilir veya sensör alımını doğrulamak için sağlanan demonstrasyon düğümlerini çalıştırabilirsiniz.

## 🤝 Katkıda Bulunma: Warrior Topluluğuna Katılın

**Robotex Warrior Core**'un geliştirilmesi, küresel robotik topluluğuna açık bir davettir. İster SLAM uzmanı, ister kontrol sistemleri sihirbazı, ister dökümantasyon uzmanı olun; içgörüleriniz değerlidir. Kodlama standartlarımız, dal isimlendirme kurallarımız ve pull request süreçlerimiz hakkında detaylı bilgi için lütfen [CONTRIBUTING.md](CONTRIBUTING.md) dosyasını inceleyin. Birlikte daha akıllı, daha hızlı ve daha otonom bir dünya inşa edelim.

## 📄 Lisans: Açık Kaynak Gücü

Bu proje **MIT Lisansı** altında yayınlanmıştır. Bu seçim, açık işbirliğinin gücüne olan inancımızı yansıtır. Orijinal telif hakkı bildirimi korunduğu sürece, bu çekirdeği hem kişisel hem de ticari projelerde özgürce kullanabilir, değiştirebilir ve dağıtabilirsiniz. Tam yasal metin için [LICENSE](LICENSE) dosyasına bakın.

---
<div align="center">
    

    <p>© 2025 Robotex Warrior Core Projesi</p>
</div>
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>robotex warrior core — ROBOTİK</h3>

<p>
  <i>Otonom sistemler ve gerçek dünya mühendisliği için geliştirilen robotik çözüm.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/robotex_warrior_core#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-ROBOT%C4%B0K-C8102E?style=for-the-badge" alt="PROJECT FOCUS: ROBOTİK" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/robotex_warrior_core#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
