[← Kasım 2026 araştırmaları](README.md)

# AVAX Market Replay · veri ve doğruluk notu

**Test, 29 Kasım 2026:** Ücretsiz, cüzdansız paper replay için en az bir Avalanche C-Chain havuzunda veri okunabildi mi? **Evet.** Bu bir veri erişim testi; yürütme simülasyonu, pazar talebi veya uzun dönem veri tamlığı testi değil.

| Kaynak | Ölçülen örnek | Sınır |
|---|---|---|
| [GeckoTerminal Pharaoh V3 WAVAX/USDC](https://www.geckoterminal.com/avax/pools/0xf01449c0ba930b6e2caca3def3ccbd7a3e589534) | Public API’de `networks/avax/pools/0xf01449c0ba930b6e2caca3def3ccbd7a3e589534/ohlcv/hour?aggregate=1&limit=24` yanıtı **24 adet bir saatlik mum** döndürdü. Baz ve kotasyon metadata’sı WAVAX ve USDC. | Mum, emir icrası veya belirli boyutta satış kotasyonu değil. Bu cevap kesintisiz geçmişi, API SLA’sını veya üçüncü parti veri yayınlama hakkını doğrulamaz. |
| [GMX V2 Avalanche GraphQL](https://docs.gmx.io/docs/api/graphql/) | Son 20 `tradeActions`: **12 OrderCreated, 8 OrderExecuted**. 20 kayıtta lifecycle alanı dolu; funding alanı 8 kayıtta dolu. | Okunabilir olay dizini, karşıolgusal emir simülasyonu değil. GMX dizini eksik alanları `null` verebilir ve bazı saatlik snapshot’ları ileri taşıyabilir. |
| Avalanche C-Chain kamu RPC’si `https://api.avax.network/ext/bc/C/rpc` | Aynı pool için `101741187–101741681` aralığı, `eth_getLogs` ile beş adet 99 blokluk sorguda okundu: **101 log**, bunların **48’i standart V3 Swap topic’iyle** eşleşti. Son blok zamanı `2026-11-29T19:24:57Z`. | İlk 500 blokluk sorgu bu endpointte **100 blok üst sınırı** hatası verdi; dar sorgular çalıştı. Topic eşleşmesi, işlem dekodlamasının tamlığı ya da olay sıralamasının ayrıca denetlendiği anlamına gelmez. |

**Üç farklı doğruluk seviyesi:**

1. **Mumla antrenman:** Sonraki mumları gizle. Karar, geçerli son gözlemden sonra kaydedilir. Senaryo koşulu ve maliyet modeli ekranda görünür. Aynı mum içinde hem stop hem hedef görülürse hangisinin önce olduğunu varsayma; sonucu belirsiz işaretle.
2. **Gerçek olay kaydı:** Pinlenmiş blok aralığı, havuz adresi ve olay sırasına göre replay; gerçek swap sırası ile eldeki kayıtların yeniden üretilebilmesi. Eksik blok veya eksik likidite durumu varsa sonuç `incomplete`. Ham loglar, bizim varsayımsal emrimizin gerçekleşeceği anlamına gelmez.
3. **Boyut duyarlı simülasyon:** Yalnız tick/likidite durumu ve protokol matematiği yeniden kurulabildiğinde ayrı mode. Karar anındaki örnek maliyet tahminidir; gerçek emrin geçmiş piyasa davranışını nasıl değiştireceğini veya MEV’yi garanti etmez. İlk deneye dahil değil.

**Daha derin ikinci proje: GMX Position Replay.** İlk spot deney tutarsa, önce mevcut üç örnek pozisyonun açılış, yürütme, ücret/funding ve kapanışını zincir kanıtıyla mutabık kıl. Sonra ayrı bir karşıolgusal mod için oracle anı, keeper gecikmesi, fiyat etkisi ve likidasyon koşullarını modelle. Veri alanı eksikse bilinmiyor olarak göster. Canlı işlem veya emir otomasyonu yok.

## Alternatifler ve ayrım

- [TradingView](https://www.tradingview.com/support/solutions/43000692816-how-much-data-is-available-for-bar-replay/) günlük çözünürlükte mevcut tarihçeyi, ücretli seviyelerde farklı intraday geçmiş derinliklerini belgeler; Ultimate tick replay ayrı. Tüm TradingView’ün ücretsiz klonu hedef değil.
- [KryllOS](https://kryll.io/xray/avalanche-2/) zaten AVAX fiyatıyla strateji backtest’i tanıtıyor. **AVAX fiyatı oynatmak boşluk değil.** Aday fark, Avalanche C-Chain havuzuna özgü doğrulanabilir olaylar ve eğitmenin paylaşabildiği, tekrar üretilebilir karar senaryosu.
- [CoinGecko/GeckoTerminal](https://docs.coingecko.com/) Demo ve Pro erişimini ayırır. Public API cevap verdi diye ürünün hosted veri bütçesi sınırsız veya yeniden dağıtım lisansı verilmiş sayılmaz. Ücretsiz katman, küçük/önceden derlenmiş senaryolar ve self-host dışa aktarma ile sınırlanabilir.
- [Bitquery](https://bitquery.io/blockchains/avalanche-blockchain-api) C-Chain tam tarihçesini güncel sayfasında **$150/ay veri eklentisi** olarak listeliyor. Tek protokol/tek pencereli replay buna dar bir alternatif olabilir; tam arşiv API’sinin ikamesi değil.

## İlk deney

Eğitmen veya DeFi topluluk yöneticisi iki kısa senaryo seçer: aynı ücret ve kurallarla biri sakin, diğeri oynak bir kesit. Katılımcı ilerlemeden önce karar verir, sonda neden belirli bir sonucun çıktığını görebilir. Bir eğitmenin linki kendi oturumuna eklemesi ve pilot oyuncuların hatırlatma/ödül olmadan ikinci senaryoyu açması hedef. Kart olmadan giriş; spot ve sanal bakiye; leaderboard veya para ödülü yok. İki senaryo aynı pinlenmiş veriden tekrar üretilemiyorsa veya eğitmen bunu normal grafik yerine kullanmak istemiyorsa ürünü genişletme.
