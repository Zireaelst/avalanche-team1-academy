# Dungeon Odds ve genişletilmiş fikir havuzu
30 Kasım 2026 — ürün hipotezleri; rakip ve talep doğrulaması bekliyor.

## Dungeon Odds (Dead Odds / Deathwish)
Kullanıcı önerisi: Dead Cells benzeri retro pixel-art roguelike. Oyuncu dungeon öncesi kendi başarısını tahmin eder; örneğin 1 AVAX koyup başarı halinde 2 AVAX alma konsepti. Bu gerçek para modeli onaylanmış tasarım değildir.
Oyun döngüsü: biome ve loadout seçimi → tamamlanabilir challenge seçimi → koşulları sabitleme → combat/loot/boss → sonuç doğrulama → progression.
İlk sürüm: ücretsiz, satın alınamayan, devredilemeyen, nakde çevrilemeyen oyun puanları; dungeon clear, boss, süre, hasarsız tamamlama gibi challenge'lar. Gerçek para olmadan eğlenceyi test et.
Ödül modelleri: XP/kozmetik, ücretsiz sezon leaderboard, sponsor destekli ücretsiz yarışma (hukuki değerlendirme şart). Gerçek AVAX stake/payout ayrı araştırma; fon kaynağı, adalet, hile, bot, yaş sınırı, oyuncunun kendi başarısızlığını seçebilmesi, tüketici koruma ve kumar mevzuatı kritik. 1 AVAX → 2 AVAX örneği ekonomik sürdürülebilirlik garantisi değildir.
İlk kullanıcı: roguelike oyuncusu. Referanslar [Dead Cells](https://dead-cells.com/), [Noita](https://noitagame.com/). Rakip taraması (30.11, web araması): birebir aynı mekaniği doğrulayamadım. En yakın örnekler Don't Die (skill tabanlı kripto roguelike, sponsorlu haber), Mistwick (1v1 wager) ve Rogue Roulette (kripto olmayan kumar temalı roguelike). Güven, VRF ve hukuk notları için [çapraz inceleme §5](cross-review-and-decision.md).
48 saat: tek biome, bir boss, üç challenge, ücretsiz skor, basit run kaydı. Aynı oyuncuya prediction açık/kapalı iki deneyim; 10 oyuncudan 6 bitirme ve 3 gönüllü tekrar hedefi. Prediction eğlenceyi artırmıyorsa çıkar.
Teknik: offchain oyun motoru, Fuji'de challenge/sonuç commitment prototipi. Deterministik seed tek başına dürüst oyun ispatı değildir. C-Chain yeterli; özel L1 sadece gerçek işlem yükü/operatör ihtiyacında. Mainnet ödüller kapsam dışı.

## Ek 16 aday
Bunlar önceki sohbetin yeni brainstorming çıktılarıdır; yeni bağımsız pazar araştırması tamamlanmadı. Rakip bağlantıları araştırma başlangıç noktalarıdır.
| Aday | Problem / ilk kullanıcı | Analog | İlk test / kill | Avalanche |
|---|---|---|---|---|
| Blackvault | Extraction RPG; indie oyuncu | Dark and Darker | Tek ücretsiz run; tekrar yoksa bırak | Taşınabilir loot, ekonomi sonradan |
| Relic Foundry | Oyunlar arası crafting; stüdyo | Enjin | İki mock oyun, gerçek stüdyo isteği yoksa bırak | ICM/ICTT, bağımsız L1 |
| Familiar | Ortak dijital pet; arkadaş grubu | Tamagotchi | 5 grup, ödülsüz tekrar | Sahiplik, başlangıçta DB yeter |
| Ghost Run | Asenkron speedrun; arcade oyuncu | Trackmania | Tek günlük seed ve ghost, tekrar yarışı | Sezon kayıtları, Fuji |
| Exposure | Ortak collateral riskini görmeyen DeFi kullanıcısı | [DeBank](https://debank.com/) | 5 portföy, yeni risk bulgusu yoksa bırak | C-Chain pozisyon grafiği; oracle/veri |
| Execution Receipt | İşlem maliyetini anlamayan trader | [Dune](https://dune.com/) | 10 gerçek swap makbuzu, wallet ilgisi | C-Chain logs; quote verisi yoksa tahmin etiketi |
| Market Hours | RWA entegrasyonunda market hours ve stale price | [Dinari](https://docs.dinari.com/) | Bir issuer ve 5 geliştirici | C-Chain feed; lisans ve takvim doğruluğu |
| Tradeprint | Manuel trading journal | [TradeZella](https://www.tradezella.com/) | 5 trader, gerçek import ve ikinci kullanım | C-Chain geçmiş işlemler; cost basis doğruluğu |
| EventHook | Self-hosted event webhook | [Alchemy](https://www.alchemy.com/), [QuickNode](https://www.quicknode.com/) | Tek kontrat, retry ve dedup; 1 repo kurulumu | C-Chain/L1 RPC, reorg ve güvenilir delivery |
| ChainFlags | DApp ağ/sürüm bazlı config | [LaunchDarkly](https://launchdarkly.com/) | Tek app ve iki ağ; yönetim ihtiyacı yoksa DB | Governance bağlı config; gizli flag onchain değil |
| RPC Atlas | RPC kalite kıyaslama | [Chainlist](https://chainlist.org/) | 3 RPC, tekrarlanabilir ölçüm; geliştirici tercihini değiştirmiyorsa bırak | C-Chain ve L1 archive/latency |
| Forkroom | Paylaşılabilir regresyon ortamı | [Tenderly](https://tenderly.co/), [Foundry](https://getfoundry.sh/) | Bir gerçek hata fixture; ICM Replay Kit örtüşmesi | Avalanche fork, archive erişimi |
| AgentMeter | Görev başı model/API/x402 maliyeti | [Langfuse](https://langfuse.com/) | 1 agent ve 10 iş; maliyet kararı değişiyor mu | x402 settlement korelasyonu; Agent Spend Inbox'tan farklı |
| ComputeCheck | Compute sağlayıcı reliability | [Akash](https://akash.network/) | 3 sağlayıcıda aynı benchmark; alıcı ilgisi | İmzalı ölçüm kayıtları; chain şart değil |
| Keyless | Taşınabilir yazılım lisansı | [Keygen](https://keygen.sh/) | 2 bağımsız doğrulayıcı; tek issuer ise normal DB | Attestation ve sahiplik; IP ve lisans koşulları |
| Proof of Service | Ödeme sonrası API teslimat uyuşmazlığı | [x402](https://www.x402.org/) | Mock başarılı/başarısız çağrı, 1 sağlayıcı görüşmesi | Ödeme/receipt eşleştirme; bağımsız doğrulama, privacy |
## Öncelik
Dungeon Odds consumer shortlist'e eklenir, Dungeon Relay ayrı alternatif kalır. Teknik ChainGuard CI ve hızlı pilot Milestone korunur. Yeni adaylar rekabet, mevcut repo örtüşmesi, maliyet ve gerçek müşteri açısından henüz elenmedi.
