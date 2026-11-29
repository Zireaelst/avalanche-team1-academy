[← Kasım 2026 araştırmaları](README.md)

# Çapraz inceleme ve ortak karar · 30 Kasım 2026

Bu belge, aynı brief'e göre bağımsız yapılmış iki araştırmayı karşılaştırır:

- **A:** [Claude raporu](claude-independent-research.md). DefiLlama, P-Chain ve Glacier API verisi 29.11.2026'da birincil kaynaktan çekildi.
- **B:** [ChatGPT raporu](independent-opportunity-research.md) ve [Dungeon Odds havuzu](dungeon-odds-and-expanded-ideas.md). B kendisini "önceki sohbetin sıkıştırılmış arşivi" olarak tanımlıyor ve rakamlarının yeniden doğrulanması gerektiğini kendisi belirtiyor.

Amaç iki raporu özetlemek değil; çelişkileri çözmek, tekrarları ayıklamak ve tek bir karar vermek.

## 1. Rakam çelişkileri ve hangisine güvenilmeli?

| Konu | A | B | Çözüm |
|---|---|---|---|
| Avalanche TVL | $430M ([API](https://api.llama.fi/v2/historicalChainTvl/Avalanche)) | $430,4M | Uyumlu. |
| Avalanche stablecoin | $0,83 Mr ([stablecoins API](https://stablecoins.llama.fi/stablecoincharts/Avalanche)) | $732M ([chain sayfası](https://defillama.com/chain/avalanche)) | İkisi farklı ölçüyor: stablecoin API'si tüm pegged USD arzını sayıyor, chain sayfası DeFi'deki stablecoin'i gösteriyor. Rakam verirken tanım da yazılmalı. |
| Q3 işlem sayıları | C-Chain 3. çeyrekte 191,9M, −%19 (Blockworks PDF alıntısı) | "Temmuz/Eylül 91,2M/31,6M"; GUNZ 39,3M, Dexalot 20,7M, Henesys 15,8M | B'nin rakamlarının penceresi belli değil. Team1'in 30 günlük Avascan verisi GUNZ ~11,6M, Dexalot ~8,7M, Henesys ~3,9M ([Team1, 12.11.2026](https://www.team1.blog/p/avalanches-latest-30-days-aave-v4)). B'deki rakamlar, pencere tanımlanmadan alıntılanmamalı. |
| Prediction market | Ekim'de $120–123 Mr kontrat hacmi; dolar bazında Kalshi ~$16,9 Mr | Haftalık $6,8 Mr; Kalshi %73 | Farklı zaman aralıkları; ikisi de mümkün. Kontrat ile dolar hacmi ayrımı mutlaka belirtilmeli. |
| "AI/NFT/DePIN için düşüş iddiası yok" | DefiLlama 30 günlük ücretleri: NFT marketplace'te Seaport $0,7M; AI Agents kategorisinin tamamı <$2M; x402 hacmi 30 günde −%35 ([402radar](https://402radar.io/stats)) | — | A'nın verisi B'deki boşluğu dolduruyor: bu kategoriler bugün gelir üretmiyor. |

## 2. B'deki düzeltilmesi gereken hackathon ifadeleri

- **Colosseum Frontier:** B, Senthos, Flovia, YieldCompass, Nomu, The Syndicate ve One Arena'yı "kategori kazananı" olarak yazmış. [Resmî sonuç sayfası](https://blog.colosseum.com/announcing-the-winners-of-the-solana-frontier-hackathon/) (26.6.2026) kategori sıralaması vermiyor. Ödüller şunlar: büyük ödül (CrowdBrain, $30k), üniversite ödülü, kamu yararı ödülü (Zoneless) ve sırasız bir Top 25. 21 kişilik Cohort 5'e bu ödüllülerin 19'u alındı ([Solana Compass](https://solanacompass.com/news/colosseum-admits-21-startups-to-its-5th-accelerator-cohort-drawn-from-the-frontier-hackathon-and-eternal-sprint)). Hızlandırıcıya alınmak ürün kanıtı değil, fon kanıtı.
- **Chainlink Convergence:** B'nin listesine Prediction Markets birincisi **TAPL** eklenmeli ([resmî](https://chain.link/blog/convergence-hackathon-winners), 6.4.2026 ⚠️).
- **Avalanche Build Games:** B'de hiç geçmiyor. Kazananlar: Meridian $100k, Forg3t $75k, The Grotto $50k ([AVAX One](https://avax-one.com/inside-the-avalanche-build-games-a-conversation-with-avax-one-coo-pete-wylie/), 2.4.2026 ⚠️). The Grotto'nun ödülden önce zaten ana ağda olduğu bildiriliyor (ikincil).
- **ETHGlobal Tokyo:** B, Tokyo finalistlerini ve 25–27 Eylül tarihini kaydetmiş. A, ethglobal.com'un bot doğrulaması yüzünden bunu doğrulayamadı. Bu bilgi B'nin kaynağına dayanıyor; ayrıca doğrulanmalı.

## 3. Repo ile örtüşen fikirler (brief'teki "tekrar etme" kuralı)

| B'deki aday | Repo'daki karşılığı | Durum |
|---|---|---|
| Market Replay | [ecosystem-deep-dive](ecosystem-deep-dive.md) ve [kanıt notu](market-replay-evidence.md) | Yeni bir fikir değil, mevcut adayın kendisi. |
| Equity Actions Lab | Equity Ops ([memo v2](avalanche-opportunity-memo-v2.md)) | Büyük ölçüde örtüşüyor. |
| Liquidation Lab | Position Lab | Repo bunu [Projection Finance](https://www.projection.finance/) zaten aynı işi yaptığı için elemişti. |
| ChainGuard CI | ICM Replay Kit ([katalog](app-opportunity-catalog.md)) | B de örtüşmeyi kendisi not etmiş. |
| SignalScore | Proof Forecast | Kısmen örtüşüyor: timestamp'li tahmin ve kalibrasyon. |
| AgentMeter / Proof of Service | Agent Spend Inbox | Kısmen örtüşüyor. |

## 4. B'de eksik olan rakipler

- **Milestone** (grant milestone ve ödeme akışı): [Karma GAP](https://www.karmahq.xyz/funders), milestone'ları EAS attestation'ı olarak zincire yazan, gasless çalışan ve olgun bir ürün `[canlı]`. Celo'da 400+ proje, 850+ grant ve 3.600+ milestone takip edildiğini söylüyor (ihraççı beyanı). Avalanche'ta kullanılıp kullanılmadığını bu kaynaklarda doğrulayamadım. Milestone'un Karma GAP'ten farkı tanımlanmadan hızlı pilot olarak seçilmemeli.
- **Dungeon Odds:** Bu kaynaklarda (web araması, 30.11.2026) "kendi run'ına bahis" mekaniğinin birebir aynısını doğrulayamadım. En yakın örnekler: skill tabanlı kripto roguelike Don't Die (sponsorlu haber, 2025 ⚠️), 1v1 wager platformu Mistwick (Devfolio, Şubat 2026 ⚠️) ve kripto olmayan kumar temalı roguelike Rogue Roulette ([Game Developer](https://www.gamedeveloper.com/press-release/become-the-ultimate-gambling-god-in-rogue-roulette), Ağustos 2026). "Rakip yok" sonucu çıkarılmamalı.

## 5. Dungeon Odds için eklenen teknik ve hukuki notlar

1. **Güven problemi:** Oyun motoru oyuncunun cihazında çalışıyorsa, sonuç oyuncunun kendi iddiasıdır. Değerli bir ödül bağlandığı anda client değiştirilerek "başardım" denebilir. Ücretsiz puanda bu kabul edilebilir bir risk. Değerli ödülde ise sunucunun yetkili olduğu bir simülasyon ya da girdi kaydından tekrar oynatma (input-log replay) şart. B de deterministik seed'in tek başına dürüst oyunu kanıtlamadığını doğru biçimde belirtmiş.
2. **Zincirin gerçek katkısı:** Tahmin, seed açıklanmadan **önce** zincire taahhüt edilir (commit). Seed, tüm taahhütler kapandıktan sonra VRF ile belirlenir. Böylece kimse seed'i önceden görüp kolay run'a tahmin yapamaz. Bu A'daki **Fair Draw** çekirdeğiyle aynı ilke (commit + Chainlink VRF v2.5, Fuji'de destekleniyor: [docs](https://docs.chain.link/vrf/v2-5/supported-networks)). Liderlik tablosunun bütünlüğünü sağlar, oyunu kendisi eğlenceli yapmaz.
3. **Gerçek para:** "1 AVAX koy, başarırsan 2 AVAX al" fiilen kurum (house) karşısında yapılan bir skill wager'ıdır. Bu, Whatnot ve Fanatics'e açılan piyango davalarıyla aynı hukuk alanına girer ([SCCG](https://sccgmanagement.com/sccg-articles/2026/10/02/whistleblower-suit-alleges-fanatics-live-random-card-breaks-operate-as-unlicensed-lotteries/), Ekim 2026). Ekonomik olarak da kurum ancak beklenen başarı oranı %50'nin altındaysa kâr eder; bu da oyuncuyu zor challenge'lara iter. B'nin tutumu doğru: kapsam dışı.

## 6. Ortak finalistler

| Rol | Seçim | Neden | Elenen alternatifler |
|---|---|---|---|
| **Consumer/gaming** | **Dungeon Odds + Fair Draw çekirdeği**: ücretsiz puan, günlük VRF seed'i ve run öncesi zincire taahhüt edilen tahmin | Gerçekten yeni olan mekanik (kendi başarını tahmin et) ucuza test edilebiliyor. Zincir, liderlik tablosu bütünlüğünü sağlayarak somut bir iş görüyor. | Dungeon Relay (mekaniği yeni değil, oyun kalitesi riski aynı), Tap Arena (Euphoria 30 günde yalnızca $1,33M hacim) |
| **En derin teknik** | **L1 Ops Check**: ChainGuard CI ile L1 Fuel Gauge birleşik | İkisinin müşterisi aynı: aktif ~70 L1 ekibi. A'nın P-Chain ölçümü bu ekiplerin listesini zaten veriyor (10 L1'de 30 günden kısa bakiyeli validator var). Tek bir görüşme turu iki hipotezi birden test eder. | Corporate Action Kit (corporate action'ın KSD çekirdeğinde yapılma riski), Dexalot FX (JPYC havuzu ~$4,5k) |
| **En hızlı pilot** | **Fair Draw**: Team1 etkinlik çekilişleri | Partner izni gerekmiyor; bir sonraki etkinlikte hemen denenebilir. | Milestone (Karma GAP'ten farkı tanımsız) |

**L1 Ops Check uyarısı:** Pazar çok küçük. Tüm L1 validator ücretleri toplamı ≈811 AVAX/ay (A, §4). Beam ve Kite'ın bakiye kümelenmesi top-up'ın zaten otomatikleştirildiğine işaret ediyor. Bu yüzden L1 Ops Check bir iş değil, grant ile fonlanacak kamu yararı aracı olarak düşünülmeli.

## 7. Karar

**Ben olsam Dungeon Odds'u seçerdim (ücretsiz puanla, Fair Draw'un commit+VRF çekirdeğiyle), ama ilk iki hafta tek satır oyun kodu yazmadan.**

**En ucuz deney:** Aynı seed'i paylaşmaya izin veren mevcut bir roguelike'ın günlük modunu kullan (ör. Slay the Spire'ın Daily Climb'ı). 20 oyuncuyu iki Discord grubuna böl:
- **A grubu:** run'dan önce "boss'u geçerim / 15 dakikanın altında bitiririm" gibi bir tahmin yazar ve tahmini hash'ler; sonuç ekran görüntüsüyle kaydedilir.
- **B grubu:** aynı run'ı tahmin yapmadan oynar.

**Bırakma koşulu:** A grubunun ödülsüz, gönüllü tekrar oranı B grubundan belirgin biçimde yüksek değilse ya da B'deki "10 oyuncudan 3 gönüllü tekrar" hedefini tutturamıyorsa. Bu durumda tahmin mekaniği eğlence katmıyor demektir ve oyun kurmaya değmez. O zaman aynı commit+VRF çekirdeğini **Fair Draw** olarak Team1 etkinliklerinde pilota çıkar; çekirdek kod boşa gitmez.

**Bu belgede yapılmayanlar:** müşteri görüşmesi, ETHGlobal sayfalarının doğrudan okunması (403) ve B'deki Tokyo/Mumbai showcase iddialarının tek tek kontrolü.
