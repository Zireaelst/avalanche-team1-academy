[← Kasım 2026 araştırmaları](README.md) · [Çapraz inceleme ve ortak karar →](cross-review-and-decision.md)

# Avalanche'ta ne inşa etmeli? Bağımsız araştırma · 29 Kasım 2026

**Kapsam.** Bu rapor ekibin `research/2026-11` klasörünü (ve eski `01-strategy`, `04-ecosystem-opportunities` klasörlerini) **yalnızca boşluk bulmak ve tekrarı önlemek için** kullanır. Ana girdi, bugün çekilen birincil veridir: DefiLlama API'leri, Avalanche P-Chain RPC'si ve Avalanche Data API (Glacier), resmî hackathon sonuç sayfaları ve proje dokümanları.

**Etiketler.** `[canlı]` çalışan ürün · `[pilot]` sınırlı gerçek kullanım · `[testnet]` · `[duyuru]` henüz ürün değil · `[ödül]` hackathon ödülü · `[metrik]` ölçüm. ⚠️ işareti, kaynağın 6 aydan eski olduğunu (29 Mayıs 2026 öncesi) ve güncelliğini yitirmiş olabileceğini gösterir. `(ikincil)`, bilginin haber veya blog kaynağından geldiğini ve birincil kaynakla doğrulanmadığını belirtir.

**Erişemediğim kaynaklar.** ethglobal.com, hem otomatik isteklerde hem tarayıcıda bot doğrulaması (HTTP 403) gösterdi. Bu doğrulamayı aşmaya çalışmadım. ETHGlobal finalist bilgisi bu yüzden ETHGlobal'in X gönderilerinden, showcase arama sonuçlarından ve haberlerden geliyor. Bu kayıtlar ikincil olarak işaretlendi.

---

## 0. Repo araştırmasındaki boşluklar ve eskiyen iddialar

| # | Repo'daki durum | Bugün bulduğum | Sonuç |
|---|---|---|---|
| 1 | Perakende DeFi fikirleri (Market Replay, AfterBell, Stock Lens) aktif bir Avalanche trader kitlesini varsayıyor. Düşüşün boyutu ölçülmemiş. | Avalanche DeFi TVL'i **$2,18 Mr'dan (1 Eki 2025) $430M'a (29 Kas 2026)** indi (−%80). DEX hacmi **$17,4 Mr'dan (Eyl 2025) $1,86 Mr'a (Kas 2026)** düştü. Stablecoin arzı **$2,24 Mr'dan (Oca 2025) $0,83 Mr'a** geriledi. Zincirin 30 günlük ücretleri **$7,7M** ve bunların en büyük kalemleri BUIDL, Centrifuge ve Grove. [DefiLlama TVL API](https://api.llama.fi/v2/historicalChainTvl/Avalanche), [DEX](https://api.llama.fi/overview/dexs/Avalanche), [ücretler](https://api.llama.fi/overview/fees/Avalanche), [stablecoin](https://stablecoins.llama.fi/stablecoincharts/Avalanche) `[metrik, 29.11.2026]` | Avalanche, perakende DeFi zincirinden **kurumsal/RWA zincirine** kayıyor. Perakende DeFi'ye dayanan fikirlerde dağıtım riski repo'da yazılandan büyük. |
| 2 | Hackathon kanıtı büyük ölçüde Solana Stocklana, BNB Hack ve Team1 Africa'dan geliyor. | Colosseum Frontier, Chainlink Convergence, ETHGlobal Cannes/NY/Mumbai, Sui Overflow ve Avalanche Build Games incelenmemiş (bkz. §3). | Repo, hackathonlarda hangi temaların kazandığını ölçmemiş. Bu raporda temalar çıkarıldı. |
| 3 | v1 memo'su (Verdant) agent ödemelerini 1 numaralı fırsat olarak koyuyor. v2 bunu zaten geri çekiyor. | x402'nin son 30 günü: **$156.830 hacim (−%35), 4,44M işlem (−%42)**, çoğu Base'de ([402radar](https://402radar.io/stats), 23.11.2026). Team1'in kendi makalesi de Avalanche'ta adı verilebilecek bir agent uygulaması olmadığını söylüyor ([Team1, 26.11.2026](https://www.team1.blog/p/the-economics-of-agent-payments)). | v2'nin geri çekilmesi doğru. Agent ödemeleri bugün işlem sayısında var, parada yok. |
| 4 | v1'deki "RWA $31 Mr" rakamı bir KuCoin haberinden geliyor (ikincil). | rwa.xyz verisini kullanan The Block, tokenize RWA'yı **$41,4 Mr**, hisseleri **$3,56 Mr** olarak veriyor (19.11.2026) ([The Block](https://www.theblock.co/data/real-world-assets/rwa-market-cap-by-asset-class)). "$451 Mr" gibi rakamlar stablecoin'leri de içeren başka bir tanıma dayanıyor (ikincil). | Eski rakam güncellenmeli ve tanımı açıkça yazılmalı. |
| 5 | Kurumsal örneklerde NYSE, Dinari ve OKXICE var. | Repo'da yer almayan, gerçek kullanıcıya dokunan yeni yüzeyler var: **JPYC turist vergi iadesi** (C-Chain, 1.11.2026 itibarıyla `[canlı]`), **DIFC Mahkemeleri** karar parmak izleri (C-Chain, 14.10.2026 `[canlı]`), **Kore KSD/Hanwha** (yasa 4.2.2027'de yürürlüğe giriyor) ve **MeWe/Soshi L1'i**. | Fikir 3, 4 ve 7 bu yüzeylerden doğdu. |
| 6 | L1'ler L1Beat işlem sayısıyla ölçülmüş. | ACP-77 sürekli ücret bakiyeleri P-Chain'den doğrudan okunabiliyor (bkz. §4, Fikir 6). Repo bu veriyi hiç kullanmamış. | Avalanche'a özgü, ölçülebilir bir ops problemi var. |
| 7 | Hisse fikirlerinde "C-Chain'de Dinari yaklaşık $14 bin" verisi var. | Team1, Avalanche'ın Eylül'de **tokenize hisse piyasa değerine en çok ekleme yapan zincir** olduğunu (+$245,5M, Securitize öncülüğünde) yazıyor ([Ekim özeti](https://www.team1.blog/p/avalanche-october-2026-recap), 4.11.2026). Bu ihraççının kendi beyanına dayanan `[metrik]`, perakende erişimi değil. | İki veri birbiriyle çelişmiyor. Kurumsal ihraç büyüyor, perakende likidite ise hâlâ zayıf. |
| 8 | Fiziksel TCG kategorisi repo'da hiç geçmiyor. | DefiLlama'da "Physical TCG" kategorisi 30 günde **$12,9M ücret** üretmiş. Collector Crypt tek başına $7,6M. | Gerçek gelir üreten bir tüketici kategorisi. Avalanche'ta bu sayfalarda bir karşılığını doğrulayamadım. |

---

## 1. Kategori haritası

Avalanche uyumu: ●●● güçlü · ●● orta · ● zayıf. Olgunluk değerlendirmeleri bugünkü DefiLlama kategori verisine dayanıyor ([TVL](https://api.llama.fi/protocols), [ücretler](https://api.llama.fi/overview/fees); 29.11.2026).

| Kategori → alt kategori | Ne? | Olgunluk (veri) | Avalanche uyumu |
|---|---|---|---|
| **DeFi → DEX** | AMM, CLMM, orderbook | Olgun. 30 günlük küresel hacim $247 Mr. Avalanche $1,86 Mr; en büyüğü Pharaoh V3 ($994M). | ●● C-Chain'de likidite var ama azalıyor. Dexalot ayrı bir L1 CLOB. |
| **DeFi → Lending** | Aave, BENQI, Euler | Olgun (küresel TVL $44,5 Mr). Avalanche'ta Aave V3 $216M, V4 $32,5M. | ●● Aave V4, ilk kez Ethereum dışına Avalanche'ta açıldı. |
| **DeFi → Perps** | GMX, Hyperliquid | Hyperliquid perps 30 günde $97,8M ücretle baskın. Avalanche'ta GMX $6,4M TVL. | ● Avalanche'ın payı küçük. |
| **DeFi → Yield / risk curator** | Vault'lar, "onchain capital allocator" | Büyüyor (curator TVL $9 Mr). Avalanche'ta Grove $265M, Avant $87M. | ●● Kurumsal sermaye burada. |
| **Stablecoin / ödemeler** | İhraç, kart, sınır ötesi | 30 günlük ücretlerin en büyük kalemi (ihraççılar $736M). Toplam arz $280,8 Mr; Haziran'daki $309 Mr zirvesinden aşağıda. | ●● Hyundai pilotu, Axiym, JPYC ve Ethena Pay var. Ancak Avalanche'taki stablecoin arzı düşüyor. |
| **RWA → fon/hazine** | BUIDL, Centrifuge, Grove | $41,4 Mr. Avalanche'ta tokenize hazine $545M (Team1, 3. çeyrek). | ●●● Zincir ücretlerinin büyük kısmını bu kategori üretiyor. |
| **RWA → tokenize hisse** | xStocks, Robinhood, Dinari, Securitize | $3,56 Mr. Robinhood Chain 1.7.2026'da açıldı ve TVL'i $1,0 Mr. | ●● Kurumsal tarafta (NYSE, KSD) güçlü. Perakende C-Chain erişimi zayıf. |
| **Prediction market** | Kalshi, Polymarket | Ekim'de $120–123 Mr kontrat hacmi. 30 günlük ücretler $145,6M. Bir kontratın $1 nominal sayılması hacmi şişiriyor. | ● Avalanche'ta önemli bir likidite görmedim. Regülasyon ağır. |
| **Paper trading / eğitim** | Simülasyon, replay | Ücretsiz araçlar bol. Zincir gerekmez. | ● Zincir yalnızca sonuç kanıtı için işe yarar. |
| **Gaming** | L1 oyunları, ekonomiler | Token ücretleri neredeyse sıfır (Axie 30 günde $0,1M). L1 işlem hacmi ise yüksek: GUNZ 30 günde ~11,6M işlem. | ●● Oyunlara özel L1 modeli Avalanche'a özgü. Kullanıcıyı oyun getiriyor, zincir değil. |
| **NFT → pazar yeri** | OpenSea, Joepegs | Sönüyor. OpenSea Seaport 30 günde $0,7M ücret. | ● |
| **NFT → fiziksel TCG** | Derecelendirilmiş kart, gacha | Büyüyor ($12,9M/30 gün; Collector Crypt, Courtyard). | ● Avalanche'ta doğrulanmış bir oyuncu yok. Lojistik ağır. |
| **Consumer / sosyal** | Sosyal ağlar, SoFi | SoFi ücretleri neredeyse sıfır. MeWe/Soshi L1'i var; kullanım verisi yok. | ●● Avalanche'ta kullanıcıya en çok dokunan uygulamalar kurumsal partnerler (JPYC iadesi, kart harcaması). |
| **Kimlik / itibar** | Kimlik bilgisi, belge kanıtı | Kurumsal pilotlar var: DIFC, Blerify. | ●● DIFC karar parmak izlerini C-Chain'e yazıyor `[canlı]`. |
| **AI agent ödemeleri (x402)** | Makineden makineye mikro ödeme | Hacim küçük ve düşüyor ($157k/30 gün). | ●● Ücret çok düşük (C-Chain'de transfer ~$0,001, Ava Labs, Ekim 2026). Talep yok. |
| **DePIN** | Robotik, donanım ağları | Colosseum'un büyük ödülü robotik DePIN'e gitti. Gelir sınırlı. | ● |
| **Altyapı / geliştirici araçları** | Indexer, RPC, izleme | Ücretli pazar var. | ●●● ACP-77 L1 operasyonları ve ICM ayrıntıları Avalanche'a özgü. |
| **B2B ops / hazine** | Mutabakat, şirket içi ödeme | Hyundai'nin $20.000'lık tek pilotu var. | ●● |
| **Gizlilik / ZK** | eERC, dark pool | Gizlilik TVL'i $0,75 Mr. Hackathonlarda çok kazanıyor. | ●● eERC var ama yalnızca Avalanche'a özgü değil (repo v2 de bunu düzeltmiş). |
| **Zincirler arası** | ICM/ICTT, köprüler | Olgun. Avalanche'ta CCIP $47,8M. | ●●● ICM kendi L1'ler arasında doğal. |

---

## 2. Trendler (son 6–12 ay)

### 2a. Avalanche

**Aşağı giden göstergeler** (DefiLlama, 29.11.2026, `[metrik]`):
- TVL Ekim 2025'teki **$2,18 Mr** zirvesinden **$430M**'a indi. Avalanche artık TVL'de Robinhood Chain ($1,0 Mr), Arc ($599M), Monad ($750M) ve Ink ($515M) gibi 2026'da açılan zincirlerin de gerisinde ([DefiLlama chains](https://api.llama.fi/v2/chains)).
- Aylık DEX hacmi Eylül 2025'te $17,4 Mr idi, Kasım 2026'da $1,86 Mr.
- Stablecoin arzı Ocak 2025'te $2,24 Mr idi, bugün $0,83 Mr. Küresel stablecoin sıralamasında Avalanche 12. sırada.
- C-Chain'de 3. çeyrekte 191,9M işlem yapıldı, önceki çeyreğe göre −%19 ([Blockworks Q3 PDF](https://blockworks.com/api/investor-report/state-of-avalanche-q3-2026/pdf)).

**Yukarı giden göstergeler** (kurumsal ve RWA):
- Tokenize ABD hazine tahvilleri **$545M**'a ulaştı (3. çeyrekte +%14). BUIDL'ın Avalanche'taki kısmı **$481,5M**, yani toplam BUIDL'ın yaklaşık %22'si. Team1 bu veriyi rwa.xyz'e dayandırıyor ([Team1, 12.11.2026](https://www.team1.blog/p/avalanches-latest-30-days-aave-v4)) `[metrik]`.
- Kart harcaması 3. çeyrekte **$10,05M** ile rekor kırdı (+%74). Axiym 3. çeyrekte **$529M** işlem hacmine ulaştı ([Blockworks Q3](https://blockworks.com/api/investor-report/state-of-avalanche-q3-2026/pdf)) `[metrik]`.
- **NYSE:** Avalanche'ın kayıt ve mutabakat teknolojisi seçildi `[duyuru]`. Bu, perakende kullanıcının C-Chain üzerinden erişebileceği anlamına gelmiyor. Emir eşleştirme NYSE'nin Pillar sisteminde kalıyor, dağıtım broker-dealer'lar üzerinden yapılacak ve düzenleyici onaya bağlı ([ICE](https://ir.theice.com/press/news-details/2026/The-New-York-Stock-Exchange-Develops-Tokenized-Securities-Platform/default.aspx), [NYSE](https://www.nyse.com/research/insights/nyse-transfer-agent-partners)). Repo v2 bu ayrımı doğru yapmış.
- **Kore:** Yasa 4.2.2027'de yürürlüğe giriyor. İlk aşama özel MMF'leri, özel tahvilleri, tröstteki halka açık olmayan hisseleri ve bölünmüş ürünleri kapsıyor. KSD'nin Besu, Fabric **ve Avalanche** ile bağlantı kurduğu bildiriliyor (ikincil). FSC belgesi zincir adı vermiyor. Hanwha'nın Avalanche ve Besu üzerinde bir platformu tamamladığı da bildiriliyor (ikincil) ([The Block, 7.9.2026](https://theblock.co/news/business/2026-09-07-south-korea-hanwha-tokenized-securities-platform-avalanche-413652), [Tracee](https://traceegroup.com/briefings/south-korea-fsc-tokenized-securities-roadmap)) `[duyuru]`.
- **Hyundai:** Hyundai Motor America'dan Hyundai Motor Mexico'ya USDT ile **$20.000** gönderildi, ortalama süre ~7 dakika. Yaygınlaştırma takvimi yok ([Team1, 10.11.2026](https://www.team1.blog/p/seven-minutes-to-settlement-inside)) `[pilot]`.
- **JPYC vergi iadesi:** Turistlerin tüketim vergisi iadesi 1.11.2026'dan beri JPYC olarak C-Chain'de ödeniyor; cüzdanı UPBOND sağlıyor ([Team1, 18.11.2026](https://www.team1.blog/p/japan-introduces-jpyc-for-tourist)) `[canlı, ihraççı beyanı]`.
- **DIFC Mahkemeleri:** 14.10.2026'dan beri karar ve duruşma kayıtlarının parmak izleri C-Chain'e yazılıyor ([Khaleej Times](https://www.khaleejtimes.com/business/dubai-court-orders-can-now-be-verified-anywhere-in-the-world-within-seconds), ikincil) `[canlı]`.
- **Helicon yükseltmesi:** Ana ağa 22.9.2026'da geçti. Kesinlik süresi 1,5–2 saniye (Ava Labs ölçümü, [Team1](https://www.team1.blog/p/the-economics-of-agent-payments)) `[metrik]`.
- **Fonlama ve programlar:** Ekosistemdeki şirketler son bir yılda >$500M topladı (Iris $43M, Kite $33M; Team1 Ekim özeti). Build Games 2026'da $1M ödül havuzu ve >2.000 başvuru vardı ⚠️ (Nisan 2026). Retro9000'in Ağustos'ta tamamlandığı bilgisi repo üzerinden Blockworks'e dayanıyor; ayrıca doğrulamadım. Team1 Japonya 10. bölüm oldu. Kasım'daki Team1 hackathonları küçük: UniHack Vietnam $3.500, Bangkok $600 ([build.avax.network/hackathons](https://build.avax.network/hackathons)).
- **L1 aktivitesi** (Avascan, 30 günlük): GUNZ ~11,6M, Dexalot ~8,7M, Henesys ~3,9M işlem. Team1 bu ölçümlerin karşılaştırılabilir olmadığını belirtiyor `[metrik]`.

### 2b. Genel blokzincir (yükselen ve sönen)

| Yükselen | Kanıt |
|---|---|
| Prediction market | Ekim'de $120,7–123,3 Mr hacim; Kalshi yaklaşık %80 pay. Dolar bazında hesaplanınca hacim çok daha düşük: Kalshi $16,9 Mr ([DeFi Rate](https://defirate.com/news/prediction-market-volume-reaches-120-7-billion-october/), [The Block data](https://www.theblock.co/data/decentralized-finance/prediction-markets/polymarket-and-kalshi-volume-monthly)). Kategori 30 günde $145,6M ücret üretti (DefiLlama). |
| Stablecoin ihraççıları | 30 günde $736M ücretle en büyük kategori. Ama toplam arz Haziran'dan beri −%9. |
| Tokenize hisse / hisseye özel zincirler | $3,56 Mr değer. Robinhood Chain TVL'i $1,0 Mr. Metric V1 30 günde $9,8 Mr DEX hacmi yaptı. |
| Trading uygulamaları | Axiom 30 günde $14,4M ücret. |
| Fiziksel TCG | $12,9M/30 gün ücret. |
| Yeni ödeme L1/L2'leri | Arc stablecoin arzı $1,73 Mr. Circle StableFX ana ağa çıktı; Circle'ın kendi belgeleri bunu "production beta" olarak tanımlıyor ([Crypto Briefing](https://cryptobriefing.com/circle-stablefx-arc-mainnet-onchain-fx/)). |

| Sönen / abartılı | Kanıt |
|---|---|
| NFT pazar yerleri | Seaport 30 günde $0,7M ücret. |
| Oyun tokenları | Axie 30 günde $0,1M. |
| AI agent tokenları ve x402 | Virtuals 30 günde $0,1M ücret. x402 hacmi 30 günde −%35. |
| Tap trading | Euphoria'nın 300k bekleme listesi vardı ama 30 günlük hacmi **$1,33M**, TVL'i $195k ([DefiLlama](https://defillama.com/protocol/euphoria-finance), 23.11.2026). |
| Genel DeFi DEX hacmi | DefiLlama aylık değişimi −%67,6 gösteriyor (30 günlük toplam $247 Mr). |

---

## 3. Hackathon kazananları ve örüntüler

### 3a. Etkinlikler (hangileri gerçekten yapıldı?)

| Etkinlik | Tarih | Durum |
|---|---|---|
| ETHGlobal Cannes | 3–5 Nis 2026 ⚠️ | Yapıldı. 10 finalist ([X](https://x.com/ETHGlobal/status/2040805013937877297)). |
| ETHGlobal New York | 12–14 Haz 2026 (bazı listelerde 8–10 Haz) | Yapıldı. 10 finalist ([X](https://x.com/ETHGlobal/status/2066247659661545564)). |
| ETHGlobal Lisbon | 24–26 Tem 2026 | Yapıldı. Sponsor kazananları var ([The Graph](https://thegraph.com/blog/ethglobal-lisbon-2026-winners/)). |
| ETHGlobal Mumbai | Kasım 2026, Devcon 8 haftası. Kaynaklar 5–7 ve 6–8 Kasım arasında çelişiyor. | Yapıldı. 8 finalist, 622 proje (ETHGlobal X gönderisi, ikincil). |
| ETHGlobal Tokyo 2026 | Finalist sayfası var ([ethglobal.com/events/tokyo2026/prizes](https://ethglobal.com/events/tokyo2026/prizes)). | Sayfaya erişemedim (403). Proje listesini doğrulayamadım. |
| ETHGlobal Bangkok 2026 | — | Bulduğum sonuçlar Kasım 2024 etkinliğine ait. Bu kaynaklarda 2026'da bir Bangkok etkinliği doğrulayamadım. |
| Colosseum Frontier (Solana) | 6 Nis–11 May 2026. Sonuçlar 26 Haz 2026'da açıklandı. | 2.857 proje ([Colosseum blog](https://blog.colosseum.com/announcing-the-winners-of-the-solana-frontier-hackathon/)). |
| Chainlink Convergence | Şubat–Mart 2026. Sonuçlar 6 Nis 2026'da açıklandı ⚠️ | 554 proje ([Chainlink](https://chain.link/blog/convergence-hackathon-winners)). |
| Avalanche Build Games | 15 Şub–Mart 2026 ⚠️ | $1M havuz, >2.000 başvuru ([AVAX One, 2.4.2026](https://avax-one.com/inside-the-avalanche-build-games-a-conversation-with-avax-one-coo-pete-wylie/)). |
| Sui Overflow 2026 | Sonuçlar 27 Ağu 2026'da açıklandı | 747 proje ([Sui](https://sui.io/blog/sui-overflow-2026-winners)). |
| Base Batches 2026 / Encode 2026 | — | Bu kaynaklarda 2026 kazanan listesi bulamadım. Base yalnızca Cohort 003 için 12 takım seçti (ikincil). |

### 3b. Öne çıkan kazananlar

"Sonrası" sütunu: **canlı** = ürün sayfasında çalışan akış doğrulandı · **hızlandırıcı** = fon/program, ürün kanıtı değil · **doğrulanmadı** = bu kaynaklarda bulunamadı.

| Proje | Ne yapıyor? | Ödül `[ödül]` | Sonrası |
|---|---|---|---|
| **Meridian** (Build Games) | Kurumsal kredi: yapılandırılmış vault'lar, AMM fiyatlı CDS, zincirler arası teminat | 1.lik, $100k | Ana ağ duyurusu bulamadım; doğrulanmadı. |
| **Forg3t Protocol** (Build Games) | AI uyumluluğu, "machine unlearning" paneli | 2.lik, $75k | Doğrulanmadı. |
| **The Grotto** (Build Games) | Bağımsız oyun yayıncılığı için Avalanche L1'i | 3.lük, $50k | Ocak 2026'dan beri ana ağda (ikincil). Runtime SDK yayınladı. **Ödül, zaten canlı olan bir ürüne verildi.** |
| **CrowdBrain** (Colosseum) | Robotik DePIN: simülasyonda eğitim, ardından gerçek robot teleoperasyonu | Büyük ödül, $30k | Hızlandırıcı (Cohort 5). |
| **Zoneless** (Colosseum) | Açık kaynak, USDC ile Stripe Connect alternatifi | Kamu yararı ödülü, $10k | Hızlandırıcı. |
| **Dropset** (Colosseum) | Zincir üstü döviz (FX) | Top 25 | Hızlandırıcı. |
| **Senthos** (Colosseum) / **Cumulant** (ETHGlobal NY) | Prediction market üzerine yapılandırılmış ürünler | Top 25 / finalist | Senthos hızlandırıcıya girdi. Cumulant doğrulanmadı. |
| **JK Index, One Arena, Traded.gg** (Colosseum) | TCG pazarı, TCG savaş oyunu, TCG süper uygulaması | Top 25 | Üçü de hızlandırıcıda. |
| **WeLikeSports** (Colosseum) | Kesintisiz fantasy havuzları; gelir havuzdaki paranın faizinden | Top 25 | Hızlandırıcı. |
| **FlowVault** (Chainlink) | Çapraz zincir sinyal skorlayan, risk kapılı DeFi vault'u | DeFi 1.liği | Doğrulanmadı. |
| **TAPL** (Chainlink) | Oracle doğrulamalı BTC tap trading | Prediction 1.liği | Doğrulanmadı. Kategori emsali Euphoria'nın hacmi düşük. |
| **SentinelCRE / CRE Risk Router** (Chainlink) | DeFi için anomali yakalayan agent ve işlem öncesi risk kapısı | CRE & AI 1.liği / Agents 2.liği | Doğrulanmadı. |
| **SSL (Stealth Settlement Layer)** (Chainlink) | Tokenize RWA için gizli emirli dark pool | Privacy 1.liği | Doğrulanmadı. |
| **ENShell** (Cannes) | Prompt injection kaynaklı kötü niyetli agent işlemlerini engelliyor | Finalist | Doğrulanmadı. |
| **Immunity** (NY) | Agent güvenliği; "antikor" yayınlayan açık kaynak protokol | Finalist | Doğrulanmadı. |
| **Canary** (NY) | Prediction market'lerin fiyatladığı parametrik sigorta | Finalist | Doğrulanmadı. |
| **CopeyBara** (Mumbai) | Protokolün arayüzü çöktüğünde ya da ele geçirildiğinde kontratlardan fon çıkarma aracı | Finalist, $7.500 (ekibin kendi beyanı) | Doğrulanmadı. |
| **RupeeRail** (Mumbai) | İnsanlar ve agent'lar için stablecoin ödemesi | Finalist + Arc track (ekibin kendi beyanı) | Doğrulanmadı. |
| **Sup Wallet** (Sui) | Kullanıcının belirlediği limitler içinde işlem yapan ve ödeyen AI agent'lı, self-custody cüzdan | Agentic Web 1.liği | Doğrulanmadı. |
| **Quay** (Sui) | Web2 işletmelerinin mevcut QR kodlarıyla kripto ödeme alması | DeFi & Payments 1.liği | Doğrulanmadı. |

### 3c. Örüntüler: kazananlar ile gerçek kullanıcı alanlar

1. **Jüriyi kazanan temalar:** agent güvenliği ve korkulukları (ENShell, Immunity, SentinelCRE, Sudont), prediction market türevleri (Cumulant, Senthos, Canary, Bench, TAPL), gizlilik (SSL, TACIT, Ghost Finance) ve stablecoin ödeme/FX (RupeeRail, Dropset, Zoneless, Quay).
2. **Gerçek parayı üreten kategoriler sıkıcı:** stablecoin ihracı ($736M/30 gün), DEX ve perps, Kalshi/Polymarket, launchpad'ler, Axiom gibi trading uygulamaları ve fiziksel TCG. Agent kategorisi DefiLlama'da 30 günde toplam ~$2M ücret bile üretmiyor.
3. **"Ödül = ürün" değil.** Colosseum'un yaklaşık 28 ödüllü projesinin 19'u hızlandırıcıya girdi; bu fon kanıtıdır, kullanıcı kanıtı değil. Build Games'in 3. ödülü zaten canlı olan bir L1'e gitti. Hype ile kullanım arasındaki farkı tap trading kategorisi gösteriyor: 300k kişilik bekleme listesine karşı 30 günde $1,33M hacim.
4. **Hayatta kalanlarda ortak nokta:** mevcut bir para akışına (ödeme, kart, ihraç) ya da mevcut bir tutkuya (kart koleksiyonu, spor) bağlanmak. Yeni bir davranış icat etmeye çalışanlar tutunmakta zorlanıyor.
5. **Avalanche'a özel ders:** Build Games kurumsal krediyi, AI uyumluluğunu ve L1 oyun altyapısını ödüllendirdi; yani B2B ve altyapıyı. Ekosistemdeki para ile jürinin eğilimi aynı yönde.

---

## 4. Pazar analizi

| Kategori | Fırsat büyüklüğü (kaynak, tarih) | Avalanche'taki lider | Diğer zincirlerdeki lider |
|---|---|---|---|
| Prediction market | Ekim'de $120–123 Mr kontrat hacmi; dolar bazında Kalshi ~$16,9 Mr. 30 günlük ücretler $145,6M. | Bu kaynaklarda anlamlı hacmi olan bir proje doğrulayamadım. DefiLlama'da dripit, NODO ve BetSwirl etiketli. | Kalshi (zincir dışı), Polymarket (Polygon), Predict Fun (BSC) |
| Stablecoin ve ödemeler | Toplam arz $280,8 Mr; ihraççı ücretleri $736M/30 gün. Avalanche'ta $0,83 Mr arz, $10M/çeyrek kart harcaması, Axiym $529M/çeyrek. | Axiym, Ethena Pay, Rain (Payments Collective) | Tether/Tron, Circle/Arc, Base |
| RWA (fon/hazine) | $41,4 Mr; Avalanche'ta hazine $545M, BUIDL $481,5M. | Grove ($265M TVL), BUIDL, Centrifuge ($263M), OpenTrade | Ondo, Securitize/Ethereum, Spiko |
| Tokenize hisse | $3,56 Mr | Securitize (Eylül'de +$245,5M, Team1 beyanı), Dinari DFN | xStocks ($696M), Robinhood Chain |
| DEX | 30 günde $247 Mr; Avalanche'ta $1,86 Mr. | Pharaoh V3/DLMM ($1,4 Mr) | Uniswap, Aerodrome, PancakeSwap |
| Fiziksel TCG ve koleksiyon | $12,9M/30 gün ücret. Whatnot'un yıllık GMV'si için kaynaklar $8–11 Mr arasında çelişiyor (ikincil). | Bu kaynaklarda doğrulayamadım. | Collector Crypt, Courtyard |
| Ücretsiz çekiliş ve hakem servisleri | random.org'un ücretli Third-Party Draw Service'i var; fiyat giriş sayısına göre artıyor ([fiyat hesaplayıcı](https://random.org/draws/pricing)). Pazar büyüklüğünü doğrulayamadım. | Bu kaynaklarda doğrulayamadım. | random.org |
| L1 validator ops | **Benim ölçümüm (P-Chain, 29.11.2026 20:50 UTC):** 77 L1, 2.044 validator kaydı, bunlardan 611'i aktif. Validator başına ücret ~1,33 AVAX/ay (512 nAVAX/s, en düşük fiyat). Toplam ücret harcaması **≈811 AVAX/ay**. Bu bir iş değil; kamu yararı veya grant ölçeğinde bir araç. | Builder Console "L1 Validator Balance" (sorgulama aracı) | Uygulanamaz (Avalanche'a özgü) |
| x402 / agent | 30 günde $157k hacim, 4,4M işlem | Kite (L1); Avalanche'ta adı verilebilecek bir agent uygulaması yok (Team1) | Base |

---

## 5. Sekiz fikir

> Repo'da daha önce ele alınan Quest Relay, Market Replay, Whiteout Guilds, Proof Forecast, Loot Receipt, Ledger, Equity Ops, Stock Lens, AfterBell, Redemption Desk, Payout Exceptions, City Circuit, ICM Replay Kit, Agent Spend Inbox ve Verdant tekrar edilmedi. **Yeni olanlar:** 1, 2, 3, 4, 5, 7. Fikir 6 eski memo'daki genel "L1 day-2 ops" başlığının dar bir dilimi. Fikir 8, repo'daki Open Pool Notebook'a komşu.
> **Avalanche'a uyarlanmış ürün:** Fikir 5 (Dropset / Circle StableFX → Dexalot L1). **Ücretli bir özelliğin açık kaynak alternatifi:** Fikir 1 (random.org Third-Party Draw).

### Fikir 1 — Fair Draw · Gaming/NFT + topluluk · açık kaynak alternatif
**Ne?** Organizatör katılımcı listesini yükler. Listenin hash'i C-Chain'e yazılır. Ardından Chainlink VRF v2.5'ten rastgele sayı istenir, kazananlar bu sayıdan deterministik olarak türetilir ve herkesin açabileceği bir doğrulama sayfası oluşur. Kullanım alanları: çekilişler, turnuva eşleştirmesi, loot ve allowlist dağıtımı.
- **İlk kullanıcı:** Team1 bölüm etkinliklerindeki çekilişler, Discord'da çekiliş yapan topluluk yöneticileri, topluluk turnuvası organizatörleri. Bugün random.org'un ücretsiz liste karıştırıcısını, kayda değer çekilişler için ücretli Third-Party Draw'u ya da OBS'teki çark eklentilerini kullanıyorlar. Sorun şu: katılımcı sonucu bağımsız olarak doğrulayamıyor, organizatöre güvenmek zorunda.
- **Rakip:** Avalanche'ta bir rakip doğrulayamadım (bakılan kaynaklar: DefiLlama Avalanche listesi, build.avax.network entegrasyonları, web araması). Analog: [random.org Third-Party Draw](https://www.random.org/draws/) `[canlı, ücretli]`. Kart break'leri için Whatnot'un kendi randomizer'ı var `[canlı]`.
- **Neden Avalanche?** Zincir gerçekten işe yarıyor: kimse değiştiremeyen, zaman damgalı bir taahhüt ve doğrulanabilir VRF kanıtı. Ama aynı işi VRF'li herhangi bir EVM zinciri de yapar. Avalanche'ın katkısı düşük maliyet (~$0,001 transfer) ve 1,5–2 saniyelik kesinlik. **Tamamı Fuji'de demo edilebilir:** Chainlink VRF v2.5 Fuji'de destekleniyor ([docs](https://docs.chain.link/vrf/v2-5/supported-networks)). Ana ağda koordinatör adresi kaynaklar arasında çelişiyor; deploy öncesi kontrol edilmeli.
- **48 saat:** CSV yükleme, Fuji'de commit ve VRF, kazanan sayfası ve "kendin doğrula" scripti. **İlk 5 kullanıcı:** UniHack Vietnam ve Team1 Japonya organizatörleri ile iki Discord sunucusu. **Bırakma koşulu:** İki hafta içinde 10 organizatörden 3'ünden azı gerçek bir çekilişte kullanırsa ya da katılımcıların %10'undan azı doğrulama linkine tıklarsa.
- **Engeller:** *Regülasyon* en büyüğü. Ücretli girişli çekiliş piyango hukukuna girer, bu yüzden yalnızca ücretsiz çekilişler hedeflenmeli. Kart break'leri bu yüzden kapsam dışı: Whatnot üçüncü taraf randomizer'ları yasaklıyor ([politika, 22.6.2026](https://help.whatnot.com/hc/en-us/articles/34107485220237-Card-Breaks-Policy)), Fanatics Live'ın da yasakladığı bildiriliyor (ikincil), eBay break'leri ön onaylı satıcılarla sınırlıyor ve platformlara karşı piyango davaları açılmış ([SCCG](https://sccgmanagement.com/sccg-articles/2026/10/02/whistleblower-suit-alleges-fanatics-live-random-card-breaks-operate-as-unlicensed-lotteries/)). *Kullanıcı kazanımı* ikinci engel: provable fairness ilgisini ölçmeden ürünü büyütmemek gerek.

### Fikir 2 — Tap Arena (paper) · prediction / paper trading
**Ne?** Para yatırılmayan, 30 saniyelik fiyat ızgarası tahmin oyunu. Canlı AVAX/BTC fiyatı kullanılır; topluluk bazında lig ve haftalık sezonlar vardır.
- **İlk kullanıcı:** Kripto topluluklarındaki gündelik oyuncular. Bugün Euphoria gibi gerçek parayla oynanan tap uygulamalarını ya da Telegram mini oyunlarını kullanıyorlar. Sorun: gerçek para riski ve yaşadıkları ülkede erişimin olmaması.
- **Rakip:** Avalanche'ta bir rakip doğrulayamadım (DefiLlama Avalanche prediction listesi: dripit, NODO, BetSwirl). Analoglar: [Euphoria (MegaETH)](https://defillama.com/protocol/euphoria-finance) `[canlı; 30 günde $1,33M hacim]` ve [TAPL](https://chain.link/blog/convergence-hackathon-winners) `[ödül; canlılığı doğrulanmadı]`.
- **Neden Avalanche?** Paper versiyonu için **zincir gerekmiyor.** Zincir yalnızca sezon sonuçlarını kanıtlamak için isteğe bağlı. Helicon kesinliği ancak gerçek parayla anlam kazanır ve gerçek para kapsam dışı.
- **48 saat:** Fiyat akışıyla çalışan web oyunu ve liderlik tablosu. **İlk 5 kullanıcı:** Team1 Discord'u. **Bırakma koşulu:** 50 oyuncu içinde ertesi gün geri dönen oranı %20'nin altında kalırsa. Euphoria'nın verisi bu kategoride yeniliğin hızla söndüğünü gösteriyor.
- **Engeller:** Fiyat verisinin gösterim lisansı. Gerçek paraya geçilirse kumar ve türev regülasyonu. Kullanıcı kazanımı. **Sekiz fikrin en zayıfı.** Listede, "hackathonda kazanan ile kullanıcı tutan ayrı şeylerdir" dersini belgelemek için duruyor.

### Fikir 3 — JPYC İade Pusulası · consumer
**Ne?** Japonya'dan ayrılırken vergi iadesini JPYC olarak alan turiste, bu bakiyeyle ne yapabileceğini gösteren salt okunur bir asistan: bakiye, çıkış yolları, maliyet ve "sonraki seyahate sakla" seçeneği.
- **İlk kullanıcı:** Japonya'ya gelen turist. Bugün UPBOND cüzdanını kullanıyor. Hipotezdeki sorun: iade gümrük onayından sonra, yani ülkeden çıkarken geliyor. JPYC'nin Avalanche'taki likiditesi de çok küçük: JPYC/USDC Uniswap V4 havuzunda ~$4.467 var ([GeckoTerminal](https://www.geckoterminal.com/avax/pools/0x550d3e6c78c07806f35b49389299932e4c9dc575fc8424d9f71b5f5cfb7ef709)) ve Avalanche'taki JPYC arzı yaklaşık ¥0,10 Mr ([chain-analyzer](https://chain-analyzer.com/en/news/jpyc-circulation-after-listing), Eylül 2026).
- **Rakip:** Avalanche'taki en yakın şey UPBOND cüzdanının kendisi ve Japan Tax Free `[canlı]`. Başka bir ekosistemde benzerini doğrulayamadım (bakılan kaynaklar: web araması, Team1 arşivi).
- **Neden Avalanche?** İadeler C-Chain'de ödeniyor; kullanıcı ve veri orada. Teknik bir katkı yok, yalnızca konum. Fuji'de sahte verilerle demo yapılabilir. Gerçek akış için gerçek iade verisi ve tercihen UPBOND ya da Japan Tax Free ile ortaklık gerekiyor.
- **48 saat:** C-Chain'de iade dağıtım adresinden çıkan transferlerin haftalık sayımı (herkese açık veri) ve tek ekranlık bir "ne yapabilirim" prototipi. **İlk 5 kullanıcı:** Team1 Japonya aracılığıyla hostellerde kalan turistler. **Bırakma koşulu:** Zincirde haftada 100'den az iade transferi görünürse ya da UPBOND zaten çıkış seçeneklerini gösteriyorsa.
- **Engeller:** *Regülasyon:* Japonya'da stablecoin aracılığı lisans gerektirir; araç yalnızca bilgi vermeli, işlem yaptırmamalı. *Likidite:* Avalanche'ta yerinde takas bugün mümkün değil. *Kullanıcı kazanımı:* turistler kısa süre kalıyor.

### Fikir 4 — Corporate Action Kit (Kore STO) · tokenize hisse/RWA
**Ne?** İzinli menkul kıymet tokenları için açık kaynak bir referans uygulama: kayıt tarihinde (record date) sahiplik anlık görüntüsü, faiz ve temettü dağıtımı, transfer kısıtları ve ICM üzerinden C-Chain'e mutabakat kanıtı.
- **İlk kullanıcı:** Kore'de 4.2.2027 için hazırlanan bir aracı kurumun ya da FairSquare benzeri bir entegratörün geliştirme ekibi. Bugün iç sistemleri ve KSD süreçlerini kullanıyorlar. Hipotezdeki sorun: zincir üstü ihraçta dağıtım ve uygunluk mantığını sıfırdan yazmak.
- **Rakip:** Avalanche'ta Hanwha/FairSquare platformunun tamamlandığı bildiriliyor (ikincil, 7.9.2026). Securitize Avalanche'ta `[canlı]`. Analog: ERC-3643 (Tokeny/T-REX). Avalanche'ta kullanımını bu kaynaklarda doğrulayamadım.
- **Neden Avalanche?** KSD'nin Avalanche ile bağlantı kurduğu bildiriliyor (ikincil; FSC belgesi zincir adı vermiyor). İzin listeli validator'lar ve izinli L1 ile ICM gerçek Avalanche özellikleri. Fuji'de mekaniğin tamamı demo edilebilir. Gerçek kullanım partner, Kore hukuku ve gerçek ihraç gerektiriyor.
- **48 saat:** Fuji'de iki L1, izin listeli token, record-date anlık görüntüsü, faiz dağıtımı ve ICM ile C-Chain'e kanıt. **İlk 5 kullanıcı:** Team1 Kore bağlantıları, FairSquare Lab ve iki aracı kurumun ar-ge ekibi. **Bırakma koşulu:** Görüşülen 3 ekip, corporate action işlemlerinin zaten merkezî kayıt kuruluşu KSD'nin çekirdek sisteminde yapıldığını söylerse. Bu oldukça olası ve kritik bir risk.
- **Engeller:** Regülasyon, partner erişimi, dil, Samsung SDS'nin KSD platformunu kurması (ikincil) ve satış döngüsünün uzunluğu.

### Fikir 5 — Dexalot FX Tahtası · DeFi · Avalanche'a uyarlama
**Ne?** Başka bir zincirde işleyen modelin Avalanche'a uyarlaması: Dropset (Solana, Colosseum Top 25) ve Circle StableFX (Arc, production beta). Önce salt okunur bir stablecoin FX kotasyon tahtası: EURC/USDC, JPYC/USDC, AUSD/USDC için Dexalot CLOB ile C-Chain AMM'lerinde $1k ve $10k için uygulanabilir fiyat, ECB referans kuruyla karşılaştırmalı. İkinci aşamada RFQ ve Dexalot L1 ile C-Chain arasında mutabakat.
- **İlk kullanıcı:** USDC ile ödeme yapan, euro ya da yen alacağı olan küçük bir şirketin hazine sorumlusu veya Axiym benzeri bir koridor operatörü. Bugün banka FX'ini ya da CEX'i kullanıyorlar. Sorun: zincir üstünde, kotasyonlu ve uygulanabilir fiyatı gösteren tek bir yer yok.
- **Rakip:** Avalanche'ta Dexalot'un kendisi `[canlı]`. EUROC/USDC'yi 2023'te listelemişti ⚠️; bugünkü durumunu doğrulamadım. Analoglar: [Circle StableFX](https://developers.circle.com/stablefx) `[production beta]` ve Dropset `[ödül + hızlandırıcı]`.
- **Neden Avalanche?** Dexalot, Avalanche üzerinde kendi L1'i olan bir CLOB ve C-Chain ile bağlantılı. Dexalot'un REST API'si Fuji ve ana ağ uç noktalarını ayırıyor (repo kaynağı). C-Chain ile L1 arasındaki taşıma mekanizması Dexalot dokümanından ayrıca doğrulanmalı. Tahta Fuji ve ana ağ verisiyle hemen yapılabilir. RFQ için piyasa yapıcı partner gerekir.
- **48 saat:** Dexalot API ve C-Chain havuzlarından derinlik çeken, referans kurla farkı gösteren tahta. **İlk 5 kullanıcı:** Payments Collective üyelerinin ops ekipleri ve Team1 Japonya/Avrupa bağlantıları. **Bırakma koşulu:** Tüm Avalanche venue'lerinde EURC/USDC için referansa 50 bp yakınlıkta uygulanabilir derinlik $50k'nın altındaysa. JPYC için bu eşiğin bugün altında olduğu biliniyor (~$4,5k havuz).
- **Engeller:** *Likidite* en büyüğü. Ardından FX/para transferi *regülasyonu* (RFQ aşamasında) ve Circle StableFX'in Arc'ta kurumları toplaması.

### Fikir 6 — L1 Fuel Gauge · geliştirici aracı / B2B ops
**Ne?** ACP-77 sürekli ücret bakiyeleri için izleme aracı: bakiyenin ne zaman biteceğinin tahmini, alarm ve imzalanmamış top-up işlemi hazırlama (multisig'e uygun). Validator bakiyesi sıfırlandığında validator pasif hale gelir ([docs](https://docs.avax.network/blog/l1-validator-fee)).
- **Veri** (benim ölçümüm, [Glacier l1Validators](https://glacier-api.avax.network/v1/networks/mainnet/l1Validators) + P-Chain `platform.getValidatorFeeState`, 29.11.2026) `[metrik]`:
  - 2.044 kayıt, 77 L1. Bunlardan **1.433'ünün bakiyesi 0** (1.228'i coqnet, 172'si CXChain, 21'i deraalpha); 7 L1'in hiç aktif validator'ı yok.
  - Aktif olanlardan **25'inin bakiyesi 7 günden, 228'inin 30 günden az** yetiyor. 10 L1'de en az bir aktif validator 30 günden kısa bakiyeye sahip.
  - **Karşı kanıt:** Beam'in 222 aktif validator'ı medyan **8,7 gün** bakiyeye sahip ve bakiyeler 5–15 gün aralığında kümelenmiş. Kite'ın 13 validator'ı medyan 13,2 gün. Bu kümelenme, büyük L1'lerin top-up'ı zaten periyodik olarak otomatikleştirdiğine işaret ediyor; bu bir çıkarım. Fiyat şu an en düşük seviyede (excess 0, hedef 10.000 validator), yani yakın vadede ücret artışı riski düşük.
- **İlk kullanıcı:** Küçük bir L1 ekibinin DevOps sorumlusu. Bugün cron ile [Console'daki L1 Validator Balance](https://build.avax.network/console) aracını ya da [dokümanda önerilen](https://build.avax.network/docs/nodes/maintain/recommended-metrics) kendi RPC alarmını kullanıyor. Sorun: hazır, ücretsiz bir alarm yok. Primary Network'e yönelik Validator Alerts ve Avalanche Notify L1 bakiyesini kapsamıyor.
- **Rakip:** Avalanche'ta Console aracı `[canlı; alarm özelliği doğrulanmadı]` ve dokümandaki kendin-yap tarifi. Başka ekosistemde Cosmos validator izleme araçları benzer (bu araştırmada ayrıca doğrulanmadı).
- **Neden Avalanche?** Problem yalnızca Avalanche'ta var. Ana ağ verisi herkese açık; partner gerekmiyor. Fuji'de de aynısı yapılabilir.
- **48 saat:** Herkese açık bakiye panosu, L1 başına Telegram/e-posta alarmı ve imzasız `IncreaseL1ValidatorBalanceTx` hazırlayıcı. **İlk 5 kullanıcı:** Bakiyesi 30 günden kısa olan 10 L1'in ekipleri (Beam, Kite ve diğerleri); Team1 aracılığıyla ulaşılabilir. **Bırakma koşulu:** İlk 10 ekibin en az 3'ü top-up'ı zaten otomatikleştirdiğini söyler ve iki hafta içinde hiçbiri abone olmazsa.
- **Engeller:** *Pazar çok küçük* (toplam ücret ≈811 AVAX/ay). Gelir yerine grant/Retro tipi fonlama gerekir. Ava Labs alarmı Console'a ekleyebilir.

### Fikir 7 — Court Credential Check · B2B ops / kimlik
**Ne?** Banka uyum ve hukuk ekipleri için toplu doğrulayıcı: DIFC mahkeme kararı PDF'i sürüklenir, hash'lenir, C-Chain'deki kayıtla karşılaştırılır ve denetim günlüğüne yazılır. Sonra başka ihraççılar da eklenebilir.
- **İlk kullanıcı:** BAE'de bir bankanın uyum operasyonu. Bugün mahkemeyle e-posta ya da telefonla doğrulama yapıyor ya da DIFC'nin sunduğu tekil doğrulamayı kullanıyor. Hipotezdeki sorun: dava yönetim sistemine entegre, toplu ve denetlenebilir bir doğrulama yok.
- **Rakip:** Avalanche'ta DIFC'nin kendi doğrulama akışı (raporlandığı haliyle `[canlı]`). Analog olarak Blockcerts türü açık doğrulayıcılar var (bu araştırmada ayrıca doğrulanmadı).
- **Neden Avalanche?** İhraççı C-Chain'i seçmiş; doğrulayıcı yalnızca zinciri okur, başka katkı yok. Fuji'de ihraççı simüle edilerek demo yapılabilir. Gerçek kullanım için DIFC'nin parmak izi yöntemi ve kontrat adresi gerekiyor.
- **48 saat:** Simüle ihraççı ve doğrulayıcı. Gerçek DIFC kontratının olaylarını okumayı dene. **İlk 5 kullanıcı:** Dubai'deki hukuk bürolarının ops ekipleri ve Team1 MENA. **Bırakma koşulu:** DIFC'nin hash yöntemi herkese açık değilse ya da DIFC'nin portalı zaten toplu doğrulama ve API sunuyorsa.
- **Engeller:** Veri erişimi (hash spesifikasyonu), kurumsal satış süresi ve tek ihraççıya bağımlılık.

### Fikir 8 — 402 Logs · AI agent / altyapı
**Ne?** Herkese açık C-Chain RPC'si `eth_getLogs` sorgusunu 100 blokla sınırlıyor (repo testi, 29.11.2026). Bu fikirde agent'lar ve küçük geliştiriciler, abonelik almadan, istek başına x402 ile USDC ödeyerek indekslenmiş log alır.
- **İlk kullanıcı:** Zincir üstü veriyle çalışan bir agent geliştiricisi. Bugün Glacier Data API'nin ücretsiz anahtarını, Routescan'i ya da Bitquery'nin $150/ay eklentisini kullanıyor. Sorun: aylık plan ve API anahtarı yönetimi.
- **Rakip:** Avalanche'ta AvaCloud Data API (Glacier) `[canlı, ücretsiz katmanı var]`. Base'de çok sayıda x402 veri uç noktası var ([402radar](https://402radar.io/stats)).
- **Neden Avalanche?** Ödeme maliyeti düşük, ama **zincir şart değil.** Fuji'de demo edilebilir.
- **48 saat:** x402 ödeme duvarlı bir log uç noktası. **İlk 5 kullanıcı:** Team1 hackathon katılımcıları. **Bırakma koşulu:** Glacier'in ücretsiz katmanı aynı sorguları karşılıyorsa. Bunun olası olduğunu düşünüyorum.
- **Engeller:** Talep (x402 hacmi 30 günde −%35) ve ücretsiz rakip.

---

## 6. Üç finalist

| Rol | Fikir | Gerekçe |
|---|---|---|
| **En güçlü consumer/gaming** | **Fair Draw** | Zincirin işe yaradığı nadir consumer akışlarından biri. Ücretli bir emsal var (random.org), demo tamamen Fuji'de yapılabilir ve ilk kullanıcılar Team1 içinde. |
| **En derin teknik** | **Corporate Action Kit** | İzinli L1, ICM, transfer kısıtları ve dağıtım mantığı birlikte. Avalanche'ın kurumsal yönüne en sıkı bağlı fikir. Dexalot FX Tahtası likidite eşiğine takılıyor. |
| **En hızlı gerçek pilot** | **L1 Fuel Gauge** | Problem zincir verisinde bugün görünüyor. Kullanıcılar tanımlı ve partner izni gerekmiyor. |

**Fair Draw**
- *Kullanıcı akışı:* Team1 Vietnam organizatörü 140 kişilik katılımcı CSV'sini yükler. Liste hash'i C-Chain'e yazılır. Organizatör "çek"e basar, VRF sonucu gelir ve 3 kazanan çıkar. Ekrana bir QR yansıtılır; katılımcı telefonundan kendi adının listede olduğunu ve sonucun nasıl türetildiğini kontrol eder.
- *En ucuz doğrulama:* Kod yazmadan önce bir sonraki iki Team1 etkinliğinde aynı çekilişi elle yap: random.org seed'i ve önceden paylaşılan bir liste hash'i ile. Kaç kişinin doğrulama linkini açtığını ve organizatörün bunu bir sonraki etkinlikte de isteyip istemediğini say.

**Corporate Action Kit**
- *Kullanıcı akışı:* İhraççı, izinli L1'de bir özel tahvil tokenı oluşturur. Kayıt tarihinde sahiplik anlık görüntüsü alınır. Faiz yalnızca izin listesindeki cüzdanlara dağıtılır. Dağıtımın kanıtı ICM ile C-Chain'e iletilir. Denetçi tek bir sayfada eşleşmeyi görür.
- *En ucuz doğrulama:* Bir hafta içinde 3 Kore entegratörü ya da aracı kurumla 30'ar dakikalık görüşme yap. Tek soru: "Tokenize özel tahvilde faiz dağıtımı ve kayıt tarihini kim hesaplayacak, KSD mi siz mi?" Cevap KSD ise projeyi bırak.

**L1 Fuel Gauge**
- *Kullanıcı akışı:* Bir L1 ekibi, kendi subnet ID'si için alarm kurar. "Bakiye 7 günün altına düştü" uyarısı gelir. Ekip, imzasız top-up işlemini indirip multisig'den imzalar.
- *En ucuz doğrulama:* Kod yazmadan önce bakiyesi 30 günden kısa olan 10 L1'e, bu raporda üretilen bakiye tablosunu kendi validator ID'leriyle gönder. Kaç ekibin cevap verdiğini, kaçının "biz zaten otomatikleştirdik" dediğini ve kaçının alarm istediğini say.

---

## 7. Karar

> **30.11 notu:** ChatGPT raporuyla çapraz incelemeden sonra ortak karar güncellendi: Dungeon Odds + Fair Draw çekirdeği. Bkz. [cross-review-and-decision.md](cross-review-and-decision.md). Aşağıdaki metin 29.11 tarihli ilk karardır.

**Ben olsam Fair Draw'u seçerdim.** Bu fikirde zincirin katkısı gerçek (kimsenin değiştiremeyeceği taahhüt ve VRF kanıtı), ücretli bir emsal var, demo partner olmadan Fuji'de tamamen yapılabiliyor, ilk kullanıcılar Team1'in kendi etkinliklerinde bulunuyor ve Avalanche'taki perakende DeFi düşüşünden etkilenmiyor. Paralel olarak L1 Fuel Gauge'u bir hafta sonunda kamu yararı aracı olarak çıkarırdım; maliyeti düşük ve L1 ekipleriyle ilişki kurmaya yarar.

**Fair Draw'u şu durumda bırakırdım:** İki haftalık manuel denemede organizatörlerin 3/10'dan azı gerçek bir çekilişte kullanırsa, katılımcıların %10'undan azı doğrulama linkini açarsa ya da hedef ülkelerde ücretsiz çekilişler için bile lisanslı çekiliş sağlayıcısı zorunluysa. Kısacası insanlar provably fair olmayı umursamıyorsa, zincir bir süs olarak kalır.

---

## 8. Kaynaklar

**Birincil veri (29.11.2026'da çekildi)**
- DefiLlama: [Avalanche TVL geçmişi](https://api.llama.fi/v2/historicalChainTvl/Avalanche), [zincirler](https://api.llama.fi/v2/chains), [protokoller](https://api.llama.fi/protocols), [DEX hacmi](https://api.llama.fi/overview/dexs), [Avalanche DEX](https://api.llama.fi/overview/dexs/Avalanche), [ücretler](https://api.llama.fi/overview/fees), [Avalanche ücretleri](https://api.llama.fi/overview/fees/Avalanche), [stablecoin (tümü)](https://stablecoins.llama.fi/stablecoincharts/all), [stablecoin (Avalanche)](https://stablecoins.llama.fi/stablecoincharts/Avalanche), [zincir bazında stablecoin](https://stablecoins.llama.fi/stablecoinchains), [Euphoria](https://defillama.com/protocol/euphoria-finance)
- Avalanche: [Glacier l1Validators](https://glacier-api.avax.network/v1/networks/mainnet/l1Validators), P-Chain RPC `platform.getValidatorFeeState` / `getValidatorFeeConfig` (`https://api.avax.network/ext/bc/P`), [L1 validator ücret dokümanı](https://docs.avax.network/blog/l1-validator-fee), [önerilen metrikler](https://build.avax.network/docs/nodes/maintain/recommended-metrics), [Builder Console](https://build.avax.network/console), [hackathon listesi](https://build.avax.network/hackathons), [JPYC entegrasyonu](https://build.avax.network/integrations/jpyc)
- [Chainlink VRF v2.5 desteklenen ağlar](https://docs.chain.link/vrf/v2-5/supported-networks) · [random.org Draws](https://www.random.org/draws/) · [random.org fiyat hesaplayıcı](https://random.org/draws/pricing) · [Whatnot Card Breaks Policy](https://help.whatnot.com/hc/en-us/articles/34107485220237-Card-Breaks-Policy) · [Circle StableFX docs](https://developers.circle.com/stablefx) · [GeckoTerminal JPYC/USDC (Avalanche)](https://www.geckoterminal.com/avax/pools/0x550d3e6c78c07806f35b49389299932e4c9dc575fc8424d9f71b5f5cfb7ef709) · [402radar](https://402radar.io/stats) · [agenteconomy.to](https://agenteconomy.to/x402)

**Resmî hackathon sonuçları**
- [Colosseum Frontier kazananları, 26.6.2026](https://blog.colosseum.com/announcing-the-winners-of-the-solana-frontier-hackathon/) · [Cohort 5 (Solana Compass, 29.6.2026)](https://solanacompass.com/news/colosseum-admits-21-startups-to-its-5th-accelerator-cohort-drawn-from-the-frontier-hackathon-and-eternal-sprint)
- [Chainlink Convergence kazananları, 6.4.2026 ⚠️](https://chain.link/blog/convergence-hackathon-winners) · [Sui Overflow 2026, 27.8.2026](https://sui.io/blog/sui-overflow-2026-winners)
- ETHGlobal (sayfalar 403 verdi; X gönderileri ve ikincil kaynaklar): [Cannes ⚠️](https://x.com/ETHGlobal/status/2040805013937877297), [New York](https://x.com/ETHGlobal/status/2066247659661545564), [Mumbai prizes](https://ethglobal.com/events/mumbai/prizes/), [Tokyo 2026 prizes](https://ethglobal.com/events/tokyo2026/prizes), [Immunity showcase](https://ethglobal.com/showcase/immunity-eg56a), [Lisbon (The Graph)](https://thegraph.com/blog/ethglobal-lisbon-2026-winners/), [crypto.news Cannes](https://crypto.news/ai-agents-privacy-and-prediction-markets-define-ethglobal-cannes-2026-finalists/)
- Build Games: [Team1 duyurusu, 20.1.2026 ⚠️](https://www.team1.blog/p/build-games-offers-1m-to-crypto-builders) · [AVAX One, 2.4.2026 ⚠️](https://avax-one.com/inside-the-avalanche-build-games-a-conversation-with-avax-one-coo-pete-wylie/) · [Team1 Mart özeti ⚠️](https://www.team1.blog/p/avalanche-march-2026-recap) · [The Grotto Runtime SDK (ikincil)](https://egamers.io/avalanche-indie-game-dev-platform-grotto-releases-runtime-sdk/)

**Ekosistem ve haber kaynakları (ikincil veya ihraççı beyanı)**
- Team1: [Ekim 2026 özeti](https://www.team1.blog/p/avalanche-october-2026-recap), [Son 30 gün / Aave V4](https://www.team1.blog/p/avalanches-latest-30-days-aave-v4), [Hyundai pilotu](https://www.team1.blog/p/seven-minutes-to-settlement-inside), [JPYC iadesi](https://www.team1.blog/p/japan-introduces-jpyc-for-tourist), [Agent ödemelerinin ekonomisi](https://www.team1.blog/p/the-economics-of-agent-payments), [MeWe/Soshi](https://www.team1.blog/p/mewe-on-avalanche-a-new-approach), [arşiv](https://www.team1.blog/archive)
- [Blockworks State of Avalanche Q3 2026](https://blockworks.com/api/investor-report/state-of-avalanche-q3-2026/pdf) · [The Block RWA verisi](https://www.theblock.co/data/real-world-assets/rwa-market-cap-by-asset-class) · [rwa.xyz stocks](https://app.rwa.xyz/stocks)
- Prediction market: [DeFi Rate](https://defirate.com/news/prediction-market-volume-reaches-120-7-billion-october/), [The Block data](https://www.theblock.co/data/decentralized-finance/prediction-markets/polymarket-and-kalshi-volume-monthly), [TokenPost](https://www.tokenpost.com/news/investing/46214)
- Kore: [The Block, Hanwha](https://theblock.co/news/business/2026-09-07-south-korea-hanwha-tokenized-securities-platform-avalanche-413652), [Tracee Group](https://traceegroup.com/briefings/south-korea-fsc-tokenized-securities-roadmap)
- NYSE/ICE: [ICE](https://ir.theice.com/press/news-details/2026/The-New-York-Stock-Exchange-Develops-Tokenized-Securities-Platform/default.aspx), [NYSE](https://www.nyse.com/research/insights/nyse-transfer-agent-partners)
- DIFC: [Khaleej Times](https://www.khaleejtimes.com/business/dubai-court-orders-can-now-be-verified-anywhere-in-the-world-within-seconds), [Crypto Briefing](https://cryptobriefing.com/avalanche-difc-courts-document-verification/)
- JPYC: [chain-analyzer](https://chain-analyzer.com/en/news/jpyc-circulation-after-listing)
- Break hukuku: [SCCG](https://sccgmanagement.com/sccg-articles/2026/10/02/whistleblower-suit-alleges-fanatics-live-random-card-breaks-operate-as-unlicensed-lotteries/), [eBay chance listings](https://www.ebay.com/help/policies/prohibited-restricted-items/chance-listings-policy?id=4311), [Athlon (Whatnot GMV)](https://athlonsports.com/collectibles/whatnot-unregulated-casino-arbitration-collectors)
- Circle StableFX: [Crypto Briefing](https://cryptobriefing.com/circle-stablefx-arc-mainnet-onchain-fx/) · x402: [Fireblocks](https://www.fireblocks.com/blog/agent-economy-numbers-x402-data)
- Repo: [Kasım 2026 araştırmaları](README.md)
