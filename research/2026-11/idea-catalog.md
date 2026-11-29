[← Kasım 2026 araştırmaları](README.md)

# Avalanche fikir kataloğu · 30 Kasım 2026

Repo araştırmaları (Temmuz ve Kasım 2026), [ChatGPT raporu](independent-opportunity-research.md), [Dungeon Odds havuzu](dungeon-odds-and-expanded-ideas.md), [Claude raporu](claude-independent-research.md) ve diğer ekosistemlerden taşınabilecek ürünler tek listede. Finalistler ve karar: [çapraz inceleme](cross-review-and-decision.md).

**96 fikir · 10 kategori · 3 finalist · 30 port · 14 örtüşen/elenen**

**Durum:** Finalist = ortak karardaki ilk üç · Aday = elenmemiş · Örtüşüyor = başka bir fikrin kopyası ya da çok yakını · Elendi = kanıtla düşürüldü · Port = başka bir zincirde çalışan, Avalanche'a taşınabilecek ürün.  
**Avalanche uyumu:** ●●● zincir/Avalanche özelliği şart · ●● faydalı · ● zincir opsiyonel.  
**Traction:** DefiLlama 30 günlük ücret ([API](https://api.llama.fi/overview/fees), 29.11.2026). "Avalanche'ta yok" bilgisi DefiLlama'nın zincir listesine dayanıyor; indekslenmemiş dağıtımlar olabilir. Hackathon portlarında ödül var ama kullanım doğrulanmadı.

## Kategoriler

- [Gaming & NFT](#game) (14)
- [Consumer & sosyal](#cons) (8)
- [Prediction & paper trading](#pred) (12)
- [Tokenize hisse & RWA](#rwa) (13)
- [DeFi](#defi) (11)
- [Stablecoin & ödemeler](#pay) (6)
- [Geliştirici araçları & altyapı](#dev) (14)
- [B2B ops & hazine](#b2b) (4)
- [AI agent & x402](#ai) (10)
- [Kimlik, gizlilik & belge](#id) (4)

<a id="game"></a>

## Gaming & NFT

_Oyun gücü ödemez; oyuncuyu oyun getirir. Ücret üreten tek alt kategori fiziksel TCG._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| **Dungeon Odds** | Finalist | ChatGPT | ●●○ | Retro roguelike; oyuncu run'dan önce kendi başarısını tahmin eder. İlk sürüm ücretsiz, devredilemez puanla. | Ortak karar. Tahmin, seed açıklanmadan önce zincire yazılır; seed VRF ile belirlenir. Önce Discord'da oyun kodu yazmadan test edilecek. |
| **Fair Draw** | Finalist | Claude | ●●○ | Çekiliş, turnuva eşleştirmesi ve loot dağıtımı için açık kaynak, doğrulanabilir çekiliş (commit + Chainlink VRF). | Ücretli emsali random.org Third-Party Draw. Kart break'leri kapsam dışı: Whatnot üçüncü taraf randomizer'ları yasaklıyor. |
| Relic Foundry | Aday | ChatGPT | ●●● | Oyunlar arası crafting; ICM/ICTT ile bağımsız L1'ler. | Gerçek bir stüdyo isteği yoksa bırak. |
| Whiteout Guilds | Aday | Repo · Kasım | ●○○ | Cüzdansız, 8 dakikalık tarayıcı co-op oyunu; sezon kupaları isteğe bağlı olarak zincire yazılır. | Bırakma: NFT olmadan da eğlenceli değilse. |
| Loot Receipt | Aday | Repo · Kasım | ●○○ | Oyun eşyası için doğrulanmış satış, net ücret ve "nerede kullanabilirim" makbuzu. | Off The Grid'in KYC ve çekme kısıtları ilk somut yüzey. OTG Shark rakip. |
| Checkpoint Clash | Aday | Repo · Kasım | ●○○ | Fiziksel istasyonlarda 20 dakikalık takım bulmaca turu (kampüs, festival). | City Circuit ile aynı pilot kanalını kullanır. |
| Blackvault | Aday | ChatGPT | ●○○ | Extraction RPG; taşınabilir loot, ekonomi sonradan. | Analog: Dark and Darker. Oyun kalitesi riski büyük. |
| Familiar | Aday | ChatGPT | ●○○ | Arkadaş grubunun ortak dijital evcil hayvanı. | Başlangıçta veritabanı yeterli; zincir şart değil. |
| Ghost Run | Aday | ChatGPT | ●○○ | Asenkron speedrun; günlük seed ve hayalet yarış. | Analog: Trackmania. Fair Draw çekirdeğiyle günlük seed paylaşabilir. |
| Physical TCG gacha | Port | Ekosistem portu | ●●○ | Derecelendirilmiş kart paketleri dijital açılır, kart kasada saklanır, anında geri alım teklifi verilir. | Kasa ve derecelendirme partneri gerekir; gacha mekaniği kumar sınırında. Avalanche'ta karşılığını doğrulayamadım. <br>**Traction:** Collector Crypt $7,6M · Courtyard $2,0M · Gacha TCG $1,3M /30g |
| Kullanıcı adı pazarı (Fragment tipi) | Port | Ekosistem portu | ●●○ | Sosyal ağ kullanıcı adları ve numaraları için açık artırma pazarı. Avalanche'ta MeWe/Soshi L1'i için uyarlanabilir. | TON'da Telegram ile entegre olduğu için işliyor; Soshi'nin kullanım verisi yok. Spekülatif. <br>**Traction:** Fragment $34,1M /30g (TON) |
| Gamified mining (ORE tipi) | Port | Ekosistem portu | ●○○ | Fair launch, oyunlaştırılmış madencilik ve değer saklama tokenı. | Token odaklı; regülasyon ve sürdürülebilirlik riski. Solana'ya özgü topluluk dinamiği. <br>**Traction:** ORE $3,45M /30g · Avalanche'ta yok |
| TCG fiyat istihbaratı | Port | Hackathon portu | ●○○ | Kart fiyatlama, derecelendirme ve pazar verisi. | Colosseum Top 25 (JK Index). Ödül var, kullanım doğrulanmadı. |
| Dungeon Relay | Elendi | ChatGPT | ●●○ | Arkadaş grupları için asenkron dungeon; ICM ile bağımsız dünyalar. | Çapraz incelemede Dungeon Odds lehine elendi; mekaniği yeni değil. |

<a id="cons"></a>

## Consumer & sosyal

_Avalanche'ta kullanıcıya en çok dokunanlar kurumsal partnerlerin ürünleri (JPYC iadesi, kartlar)._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| JPYC İade Pusulası | Aday | Claude | ●●○ | JPYC vergi iadesi alan turiste bakiyesiyle ne yapabileceğini gösteren salt okunur asistan. | Avalanche'taki JPYC/USDC havuzu ~$4,5k; yerinde takas bugün mümkün değil. Haftada 100'den az iade görülürse bırak. |
| Quest Relay | Aday | Repo · Kasım | ●●○ | Galxe kapandıktan sonra küçük topluluklar için açık kaynak görev ve check-in aracı. | Zealy'nin ücretsiz planı aynı işi görüyorsa bırak. |
| City Circuit | Aday | Repo · Kasım | ●●○ | QR ile üç görev; kazanılan hak ikinci, bağımsız bir mekânda kullanılır. | Tek organizatör varsa veritabanı yeterli. |
| Splitloop | Aday | ChatGPT | ●●○ | Seyahat ve hackathon grupları için masraf paylaşımı ve stablecoin ile kapatma. | Analog: Splitwise. Off-ramp ve regülasyon engeli. |
| Consumer multi-L1 smart wallet | Aday | Repo · Temmuz | ●●○ | L1'leri ve gas token'larını kullanıcıdan gizleyen cüzdan. | Kalabalık ve metalaşan alan; Core zaten var. |
| Sosyal mobil trading (fomo tipi) | Port | Ekosistem portu | ●●○ | Sosyal akış, kopya trade ve gasless swap içeren mobil uygulama. | Avalanche'ta The Arena sosyal ve launchpad'i kesiyor. Perakende likidite zayıf. <br>**Traction:** fomo $5,7M · Axiom $14,4M · GMGN $6,0M /30g |
| Kesintisiz fantasy havuzları | Port | Hackathon portu | ●●○ | Kurumun pay almadığı fantasy spor havuzları; gelir, havuzdaki paranın faizinden. | Colosseum Top 25 + hızlandırıcı (WeLikeSports). Avalanche'ta faiz için Aave V3 kullanılabilir. Regülasyon ağır. |
| Arkadaş grubu trading | Port | Hackathon portu | ●○○ | Özel gruplarda tartışma ve birlikte işlem. | Colosseum Top 25 (Alpha Group Trading); uygulaması mağazada var, aktif kullanım doğrulanmadı. |

<a id="pred"></a>

## Prediction & paper trading

_Küresel olarak en çok ücret üreten 4. kategori. Avalanche'ta likidite yok, regülasyon ağır._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| GMX Position Replay | Aday | Repo · Kasım | ●●○ | Avalanche GMX pozisyonlarının açılış, funding ve kapanışını zincir kanıtıyla yeniden oynatma. | Ancak Market Replay tutarsa sıradaki adım. |
| Proof Forecast | Aday | Repo · Kasım | ●●○ | Para içermeyen tahmin ligi; kaynakla çözülen sorular ve kalibrasyon karnesi. | Analog: Metaculus, Manifold. |
| AVAX Market Replay | Aday | Repo · Kasım | ●○○ | Gerçek Avalanche havuz verisiyle cüzdansız, paylaşılabilir paper trading senaryoları. | Veri erişimi test edildi; kullanıcıyı tutup tutmadığı test edilmedi. KryllOS AVAX backtest'i zaten sunuyor. |
| AfterBell | Aday | Repo · Kasım | ●○○ | Arkadaş gruplarında bilanço tahmini; giriş ücreti ve ödül yok. | Analog: FanStocks, Stockdle. İlk tur için zincir şart değil. |
| Prop firm challenge (Propr tipi) | Port | Ekosistem portu | ●●○ | Ücretli değerlendirme: önce paper, kural ihlali olmazsa fonlanmış hesap. Kurallar ve PnL zincirde şeffaf. | Paper trading ile gerçek parayı bağlayan, ücret üreten bir model. Avalanche'ta GMX veya Dexalot üzerine kurulabilir. Sermaye ve regülasyon engeli. <br>**Traction:** Propr $1,2M /30g (Hyperliquid) |
| Yield'li prediction (Predict Fun tipi) | Port | Ekosistem portu | ●●○ | Pozisyonda bekleyen sermayeye DeFi getirisi ödeyen prediction market. | Avalanche'ta Aave V3/V4 getiri kaynağı olabilir; prediction regülasyonu aynı. <br>**Traction:** Predict Fun $6,0M /30g (BSC) |
| Polymarket tipi CLOB prediction | Port | Ekosistem portu | ●○○ | Olaylar üzerine orderbook'lu ikili kontrat pazarı. | En büyük ücret havuzu ama coğrafi kısıtlar, likidite ve lisans en ağır engeller. Avalanche'ta likidite yok. <br>**Traction:** Polymarket US $101,5M + Intl $35,5M /30g |
| Canlı maç mikro pazarları | Port | Ekosistem portu | ●○○ | Maç sırasında 5 dakikalık futbol pencereleri ve kriket over aralıkları; USDC ile kapanır. | Düşük gecikmeli kesinlik (Helicon 1,5–2 sn) yardımcı. Spor bahsi lisansı şart. <br>**Traction:** Closer $0,3M /30g (Solana) |
| Prediction üstü yapılandırılmış ürünler | Port | Hackathon portu | ●○○ | Prediction market'lerden sepet, tranş ve sigorta üreten ürünler. | ETHGlobal NY (Cumulant, Canary) ve Colosseum (Senthos). Avalanche'ta dayanak likidite yok. |
| Mention markets | Port | Hackathon portu | ●○○ | Medyada hangi kelimenin geçeceğine dair pazarlar. | Colosseum Top 25 (Mentioned). Regülasyon ağır. |
| SignalScore | Örtüşüyor | ChatGPT | ●●○ | Finans içerik üreticilerinin tahminlerinin timestamp'li sicili. | Proof Forecast ile kısmen örtüşüyor. |
| Tap Arena (paper) | Elendi | Claude | ●○○ | Para yatırılmayan, 30 saniyelik fiyat ızgarası tahmin oyunu. | Euphoria'nın 300k bekleme listesine karşı 30 günlük hacmi $1,33M. Zayıf; yalnızca ders olarak duruyor. |

<a id="rwa"></a>

## Tokenize hisse & RWA

_Avalanche ücretlerinin çoğu buradan geliyor. Perakende erişim ile kurumsal mutabakat aynı şey değil._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| Corporate Action Kit (Kore) | Aday | Claude | ●●● | İzinli L1'de kayıt tarihi, faiz/temettü dağıtımı ve ICM ile mutabakat kanıtı. | Kore yasası 4.2.2027'de yürürlüğe giriyor. Risk: corporate action'ları KSD'nin çekirdek sistemi zaten yapıyor olabilir. |
| Equity Ops | Aday | Repo · Kasım | ●●○ | Tokenize hisse listeleme kararı için kaynaklı tek sayfalık risk raporu ve uyarı. | Repo v2'nin 1 numarası. Rakipler RWA Sonar ve LATCH. Bırakma: veri izni ya da kullanan bir ekip çıkmazsa. |
| Redemption Desk | Aday | Repo · Kasım | ●●○ | Tokenize fonda geri alım akışı: uygunluk, NAV zamanı, ücret, kesim saati. | İhraççı veya saklama ortağı olmadan ilerlemiyor. |
| Market Hours | Aday | ChatGPT | ●●○ | RWA entegrasyonunda seans saatleri ve bayat fiyat kontrolü. | Dinari seans dokümanı tek kaynak; lisans ve takvim doğruluğu engel. |
| Confidential RWA issuance | Aday | Repo · Temmuz | ●●○ | Evergreen ve eERC ile cap table, kupon ödemesi ve transfer kısıtları. | Kurumsal satış ağır; MVP yavaş. |
| Stock Lens | Aday | Repo · Kasım | ●○○ | Token adresinden açılan 30 saniyelik etiket: ne tutuyorum, haklarım ne, nasıl çıkarım? | Bağımsız bir uygulama olarak değil, cüzdan entegrasyonu olarak denenmeli. |
| EU hazine fonu ihracı (Spiko tipi) | Port | Ekosistem portu | ●●○ | Avrupa'da düzenlenmiş para piyasası fonlarının tokenize ihracı. | İhraççı lisansı gerekir; builder değil kurum işi. Avalanche'ta yok. <br>**Traction:** Spiko $7,9M /30g |
| Yield'li RWA token (Ondo/Midas tipi) | Port | Ekosistem portu | ●●○ | Hazine veya kredi getirisini taşıyan, DeFi'de kullanılabilen token. | Avalanche'ta BUIDL, Grove ve OpenTrade zaten var. <br>**Traction:** Ondo $7,7M · Midas $2,4M /30g |
| Tokenize reasürans | Port | Ekosistem portu | ●●○ | Stablecoin havuzunu düzenlenmiş reasürans sözleşmelerine yönlendiren protokol. | Re zaten Avalanche'ta. Benzeri yapılmamalı. <br>**Traction:** OnRe $2,4M (Solana) · Re $2,3M (Avalanche'ta var) |
| Doğrulanabilir kredi verisi (Accountable tipi) | Port | Ekosistem portu | ●●○ | Borçlu vault'ları ve yapılandırılmış kredi için kriptografik veri doğrulama ağı. | Avalanche'ta Grove ve Galaxy CLO gibi kredi akışları var; veri partneri şart. <br>**Traction:** Accountable $2,2M /30g · Avalanche'ta yok |
| Tematik sepetler | Port | Hackathon portu | ●○○ | RWA, prediction ve perps'ten tematik yatırım sepetleri. | Colosseum Top 25 + hızlandırıcı (Cesto). |
| Tokenize gayrimenkul kredisi | Port | Hackathon portu | ●○○ | Gayrimenkul borcundan DeFi getirisi. | Colosseum Top 25 + hızlandırıcı (Housd). Figure/Hastra analog. |
| Equity Actions Lab | Örtüşüyor | ChatGPT | ●●○ | Split ve rebase için mock'lar ve teminat invariant testleri. | Equity Ops ile büyük ölçüde örtüşüyor. |

<a id="defi"></a>

## DeFi

_Avalanche TVL'i bir yılda %80 düştü; yeni perakende DeFi ürünlerinde dağıtım riski yüksek._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| Dexalot FX Tahtası | Aday | Claude | ●●● | Stablecoin FX için uygulanabilir kotasyon tahtası (Dexalot CLOB + C-Chain AMM'leri). | Dropset ve Circle StableFX'in Avalanche uyarlaması. Bırakma: 50 bp içinde derinlik $50k'nın altındaysa. |
| Exposure | Aday | ChatGPT | ●●○ | Ortak teminat riskini gösteren portföy grafiği. | Analog: DeBank. Yeni bir risk bulgusu çıkmazsa bırak. |
| Execution Receipt | Aday | ChatGPT | ●●○ | Swap'ın gerçek maliyetini (slippage, ücret, MEV) açıklayan makbuz. | Kotasyon verisi yoksa tahmin olarak etiketlenmeli. |
| Tradeprint | Aday | ChatGPT | ●○○ | Zincir geçmişinden otomatik trading günlüğü. | Analog: TradeZella. Maliyet esası (cost basis) doğruluğu engel. |
| İzole lending + curator (Morpho tipi) | Port | Ekosistem portu | ●●○ | İzinsiz izole kredi piyasaları ve risk curator'larının yönettiği vault'lar. | DefiLlama'ya göre Morpho Blue Avalanche'ta yok. Euler ve Aave V4 hub'ları kısmen karşılıyor. <br>**Traction:** Morpho Blue $36,4M /30g |
| Hisse perps (HIP-3 tipi) | Port | Ekosistem portu | ●●○ | Bağımsız deployer'ların hisse ve emtia perp'leri açtığı piyasa. | Avalanche'ta Dexalot L1 ya da GMX üzerine kurulabilir; oracle ve likidite engel. <br>**Traction:** trade[XYZ] $12,5M /30g (Hyperliquid) |
| Havuza karşı sentetik perps | Port | Ekosistem portu | ●●○ | Protokolün sahip olduğu havuza karşı BTC ve ETH perp'leri, referans fiyat ile. | GMX zaten Avalanche'ta benzer modelle çalışıyor; fark yaratmak zor. <br>**Traction:** Papertrade $10,9M /30g (HyperEVM) |
| Memecoin launchpad (pump.fun tipi) | Port | Ekosistem portu | ●○○ | Bonding curve ile token açıp likiditeye mezun etme. | The Arena Avalanche'ta launchpad'i zaten kesiyor. Talebi meme döngüsü belirliyor. <br>**Traction:** pump.fun $39,0M + PumpSwap $57,0M /30g |
| Trading terminali (Axiom tipi) | Port | Ekosistem portu | ●○○ | Yeni token'lar için hızlı alım terminali ve Telegram botu. | Avalanche'taki perakende hacim düşük olduğu için gelir de düşük olur. <br>**Traction:** Axiom $14,4M · Terminal $2,9M /30g |
| Liquidation Lab | Örtüşüyor | ChatGPT | ●●○ | Tek piyasada fiyat ve depeg şoku simülasyonu. | Position Lab ile aynı; o da elenmişti. |
| Position Lab | Elendi | Repo · Kasım | ●●○ | Aave pozisyonu için stres testi. | Projection Finance aynı işi ücretsiz ve açık kaynak yapıyor. |

<a id="pay"></a>

## Stablecoin & ödemeler

_En büyük ücret kalemi stablecoin ihracı. Avalanche'taki arz $0,83 Mr ve düşüyor._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| Payout Exceptions | Aday | Repo · Kasım | ●●○ | Tek koridorda zincirde tamamlanıp bankada dönen ödemelerin mutabakatı. | Repo v2'nin 2 numarası. TRES ve BVNK genel mutabakat yapıyor; gerçek kayıt erişimi şart. |
| x402 merchant orchestration | Aday | Repo · Temmuz | ●●○ | Avalanche işletmeleri için x402 ile fatura, mutabakat ve tahsilat. | x402 talebi küçük; yan alan olarak kalır. |
| Stripe Connect alternatifi | Port | Hackathon portu | ●●○ | Pazaryerlerinin satıcılarına USDC ile ödeme ve gelir paylaşımı; açık kaynak. | Colosseum kamu yararı ödülü (Zoneless). Avalanche'ta ICTT ile L1'deki creator gelirleri C-Chain'e taşınabilir. |
| QR ile esnaf ödemesi | Port | Hackathon portu | ●●○ | Web2 esnafının mevcut QR koduyla stablecoin kabulü. | Sui Overflow DeFi & Payments 1.liği (Quay). Avalanche'ta JPYC ve USDC ile uyarlanabilir; off-ramp engel. |
| Kripto kart (EtherFi Cash tipi) | Port | Ekosistem portu | ●●○ | Self-custody bakiyeden kartla harcama. | Avalanche'ta Ethena Pay ve Rain zaten var; kopyalanmamalı. <br>**Traction:** EtherFi Cash $3,8M /30g |
| PayFi alacak finansmanı (Huma tipi) | Port | Ekosistem portu | ●●○ | Gerçek ödeme akışlarına (ticari alacak) dayanan DeFi getirisi. | Avalanche'ta Axiym akışları bir kaynak olabilir; partner şart. <br>**Traction:** Huma $2,9M /30g · Avalanche'ta yok |

<a id="dev"></a>

## Geliştirici araçları & altyapı

_ACP-77 ve ICM gibi Avalanche'a özgü sorunlar burada. Pazar küçük ama gerçek._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| **L1 Ops Check** | Finalist | Claude | ●●● | ChainGuard CI ile L1 Fuel Gauge birleşik: ACP-77 bakiye alarmı ve L1 yapılandırma/izin invariant testleri. | Ortak karar. Müşteri aktif ~70 L1 ekibi; toplam ücret harcaması ≈811 AVAX/ay. Grant ölçeğinde bir kamu yararı aracı. |
| ICM Replay Kit | Aday | Repo · Kasım | ●●● | Gerçek bir ICM hatasından Fuji'de tekrar çalıştırılabilir regresyon vakası. | ICM Trace teşhisi hedefliyor. Gerçek hata kaydı şart. |
| L1 Settlement Diagnostics | Aday | Repo · Kasım | ●●● | İş kaydıyla eşleşmeyen zincirler arası mesajın kanıtı. | AvaCloud ve AvaPulse telemetri tarafını kapsıyor. |
| ICM/ICTT simülatörü | Aday | Repo · Temmuz | ●●● | Yerel çoklu L1 simülasyonu, test ve ücret gözlemi. | ICM Replay Kit'e komşu. |
| Open Pool Notebook | Aday | Repo · Kasım | ●●○ | Kendi RPC'nle tek havuz ve pencere için tekrar üretilebilir swap tablosu. | Bitquery'nin $150/ay eklentisine dar bir alternatif. |
| AI-native MCP toolkit | Aday | Repo · Temmuz | ●●○ | L1 deploy, operasyon ve ICM için MCP sunucusu ve copilot. | Ava Labs'in Console ve SDK'sıyla rekabet riski. |
| EventHook | Aday | ChatGPT | ●●○ | Self-host event webhook; retry ve tekilleştirme (dedup). | Analog: Alchemy, QuickNode. Reorg güvenilirliği engel. |
| RPC Atlas | Aday | ChatGPT | ●●○ | C-Chain ve L1 RPC'leri için tekrar üretilebilir kalite kıyaslaması. | Analog: Chainlist. Geliştirici tercihini değiştirmiyorsa bırak. |
| 402 Logs | Aday | Claude | ●○○ | Herkese açık RPC'nin 100 blok sınırına karşı istek başına x402 ile ödenen log uç noktası. | Glacier'in ücretsiz katmanı muhtemelen yetiyor; zayıf. |
| ChainFlags | Aday | ChatGPT | ●○○ | Ağ ve sürüm bazlı dApp yapılandırması. | Yönetim ihtiyacı yoksa veritabanı yeter. |
| L1 Fuel Gauge | Örtüşüyor | Claude | ●●● | L1 validator bakiyesinin ne zaman biteceğinin tahmini, alarm ve imzasız top-up işlemi. | P-Chain verisi: 10 L1'de 30 günden kısa bakiyeli validator var. Beam ve Kite top-up'ı muhtemelen otomatikleştirmiş. L1 Ops Check içinde. |
| ChainGuard CI | Örtüşüyor | ChatGPT | ●●● | İki test L1'inde sürüm, izin ve yapılandırma invariant'ları için GitHub Action. | ICM Replay Kit ile örtüşüyor; L1 Ops Check içinde. |
| L1 day-2 ops platformu | Örtüşüyor | Repo · Temmuz | ●●● | Validator operasyonu, yükseltme ve izleme platformu. | L1 Ops Check bunun dar dilimi. |
| Forkroom | Örtüşüyor | ChatGPT | ●●○ | Paylaşılabilir regresyon ortamı ve fork fixture. | ICM Replay Kit ile örtüşüyor. |

<a id="b2b"></a>

## B2B ops & hazine

_Satış döngüsü uzun; pilot için gerçek kayıt erişimi şart._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| Avalanche Ledger | Aday | Repo · Kasım | ●●○ | Core CSV'sinden C/P/X transferlerini eşleyen, staking ödülünü ayıran açık defter. | Koinly ve Bitwave rakip. Çıktı vergi beyanı değil. |
| Intercompany stablecoin pilotu | Aday | Claude | ●●○ | Hyundai'deki gibi grup şirketleri arası USDT/USDC transferinin işletme ve muhasebe kaydı. | Hyundai pilotu yalnızca $20k. Payout Exceptions ile komşu. |
| Milestone | Aday | ChatGPT | ●○○ | Grant operatörü için kanıt, reviewer ve ödeme önerisi akışı. | Doğrudan rakip Karma GAP (EAS ile canlı). Farkı tanımlanmadan seçilmemeli. |
| Delivery Proof | Aday | Repo · Kasım | ●○○ | Dosya teslimi, kabul ve ödeme referansını ayrı olaylar olarak kaydetme. | İki taraf bağımsız doğrulama istemiyorsa imzalı kayıt yeter. |

<a id="ai"></a>

## AI agent & x402

_Hackathonlarda çok kazanıyor; x402 hacmi 30 günde $157k ve düşüyor._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| Agent Spend Inbox | Aday | Repo · Kasım | ●●○ | Tek agent ve tek sağlayıcı için harcama kuralı ve fiş. | Gerçek bir ödeme akışı gösteren müşteri yoksa kurma. |
| Cross-L1 agent kimliği | Aday | Repo · Temmuz | ●●○ | ERC-8004 kimliği ve itibarının ICM ile L1'ler arasında taşınması. | Talep doğrulanmadı. |
| Proof of Service | Aday | ChatGPT | ●●○ | Ödeme sonrası API teslimat uyuşmazlığı için kayıt. | Bağımsız doğrulama ve gizlilik engel. |
| ComputeCheck | Aday | ChatGPT | ●○○ | Compute sağlayıcılarının güvenilirlik kıyaslaması. | Zincir şart değil. Analog: Akash. |
| Agent güvenlik korkuluğu | Port | Hackathon portu | ●●○ | Prompt injection'dan kaynaklanan kötü niyetli agent işlemlerini engelleyen katman. | ETHGlobal (ENShell, Immunity) ve Chainlink (SentinelCRE). Hackathonda çok kazanıyor; kullanım doğrulanmadı. |
| Limitli agent cüzdanı | Port | Hackathon portu | ●●○ | Kullanıcının belirlediği limitler içinde işlem yapan self-custody agent cüzdanı. | Sui Overflow 1.liği (Sup Wallet). Avalanche'ta UPBOND'un Agentic Wallet yönü var. |
| Agent spend-control engine | Örtüşüyor | Repo · Temmuz | ●●○ | Bütçe, kill-switch ve onay motoru. | Agent Spend Inbox ile örtüşüyor. |
| AgentMeter | Örtüşüyor | ChatGPT | ●●○ | Görev başına model, API ve x402 maliyeti. | Analog: Langfuse. Agent Spend Inbox'a yakın. |
| Verdant | Elendi | Repo · Temmuz | ●●○ | Agent kimliği, x402, eERC ve uyumluluğu bir arada sunan SDK. | Repo v2 geri çekti; x402 hacmi $157k/30g. |
| Agent marketplace | Elendi | Repo · Temmuz | ●●○ | x402 ile fiyatlanan agent servislerinin keşfi. | Temmuz memo'sunda elendi; keşif zayıf bir hendek. |

<a id="id"></a>

## Kimlik, gizlilik & belge

_DIFC ve Blerify gibi kurumsal pilotlar var. eERC yalnızca Avalanche'a özgü değil._

| Fikir | Durum | Kaynak | Uyum | Ne? | Not / traction |
|---|---|---|---|---|---|
| Court Credential Check | Aday | Claude | ●●○ | Bankalar için DIFC mahkeme kararlarının C-Chain'de toplu doğrulanması. | Bırakma: DIFC'nin hash yöntemi açık değilse ya da kendi portalı toplu doğrulama sunuyorsa. |
| eERC Developer Kit | Aday | Repo · Temmuz | ●●○ | Seçici ifşa arayüzü, denetçi görüntüleme anahtarı ve şablonlar. | eERC yalnızca Avalanche'a özgü değil (v2 düzeltmesi). |
| Confidential compliance SaaS | Aday | Repo · Temmuz | ●●○ | Travel rule, seçici ifşa ve eERC varlıkları için rezerv kanıtı. | Verdant'ın gelir kolu olarak düşünülmüştü. |
| Keyless | Aday | ChatGPT | ●○○ | Taşınabilir yazılım lisansı attestation'ı. | Tek ihraççı varsa normal veritabanı yeter. Analog: Keygen. |

Etkileşimli sürüm (filtre ve arama; yalnızca sahibine açık): https://claude.ai/artifact/QRDeSNutAMxZ9MSeaCPhjx
