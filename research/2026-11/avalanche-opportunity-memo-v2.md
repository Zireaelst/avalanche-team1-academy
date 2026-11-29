# Avalanche Opportunity Memo v2

**Araştırma kesiti: 29 Kasım 2026** · [Temmuz 2026 tarihli v1, GitHub sürümü](https://github.com/Zireaelst/avalanche-team1-academy/tree/4e67882342c28652f3b0620a2c968282510e7b59/04-ecosystem-opportunities)

## 1. Founder kararı

**İlk test: Avalanche Equity Ops.** C-Chain’de tokenized stock entegre etmeyi düşünen bir lending, DEX veya wallet ekibine, belirli bir tokenı ve işlem kanalını neden desteklemeli ya da şimdilik desteklememeli sorusunun kaynaklı cevabını ver. İlk ürün: entegrasyon kararı için tek sayfalık rapor ve kaynaklı olay uyarısı. Broker, borsa, oracle veya likidasyon motoru değil.

**İş tezi henüz doğrulanmadı.** İlk hedef satış değil, üç varlıkta ölçülebilir veri ve bir ekibin bu çıktıyı gerçek bir karar sürecinde kullanması. Sadece C-Chain tüketici hacmine yaslanan bir iş için mevcut Dinari verisi zayıf. Hisse pilotu çıkmazsa yeni hisse pazarı kurmaya çalışma; gerçek ödeme kayıtlarına erişebildiğin takdirde, tek bir stablecoin ödeme koridorunda mutabakat istisnalarına geç.

## 2. v1 → v2: neyi koruyoruz?

| v1 tezi | v2 kararı |
|---|---|
| **Verdant #1:** ERC-8004 + x402 + eERC + compliance | İlk ürün olmaktan çıkar. Genel agent-payment kullanımı, bu paketi satın alacak bir müşteri olduğunu göstermez. Bütçe sahibi ekip ve zorunlu bir gizlilik gereksinimi varsa tek akış olarak yeniden değerlendir. |
| eERC yalnız Avalanche’ta mümkün; SDK fırsatı | **Düzeltme:** eERC bir Solidity standardı; uygun EVM ağlarında çalışır. [Resmî doküman](https://docs.avax.network/integrations/encrypted-erc) mevcut SDK’yı da listeliyor. Tutar ve bakiye gizlenir; gönderen, alıcı ve zaman damgası görünür. Bu, hukuki uyumluluk garantisi değildir. |
| Sovereign L1 ve ICM fark yaratır | Korunur. [Dinari Financial Network](https://dinari.com/blog/dinari-launches-the-dinari-financial-network-an-omni-chain-orderbook-powered-by-avalanche) ve [Lynq](https://www.avalanche.com/about/blog/avalanche-payments-collective) kullanım örnekleri. Bir L1’in varlığı, verisinin erişilebilir ya da varlığının C-Chain’e taşınabilir olduğunu göstermez. İlk ürün için yeni L1 gerekmez. |
| L1 operasyonu / ICM ve geniş geliştirici araçları | Genel gözlemleme veya SDK’yı yeniden kurma. [Interchain SDK](https://developers.avacloud.io/avalanche-sdk/interchain-sdk/getting-started) ve [AvaPulse](https://ava-pulse.vercel.app/) benzer yüzeyleri kapsıyor veya hedefliyor. Hata alarmı değil, iş kaydıyla eşleşmeyen işlemin kanıtı daha dar bir aday. |
| Retro9000 ile başla | [Blockworks Q3](https://app.blockworks.com/report/state-of-avalanche-q3-2026) programın Ağustos’ta sonuçlandığını bildiriyor. [Team1 Builder Grants](https://www.team1.network/grants) mini başvuruyu açık, accelerator’ı komite adaylığıyla gösteriyor. Grant gelir varsayımı değil. |

## 3. NYSE, OKXICE ve Dinari: aynı şey değiller

| Sistem | Doğrulanmış durum | Builder açısından anlamı |
|---|---|---|
| **NYSE bağlantılı dijital ATS** | Kasımda Avalanche, planlanan platformun takas firmasına çekirdek kayıt ve mutabakat altyapısı olarak seçildi. [Avalanche açıklaması](https://www.avalanche.com/nyse) amaca özel, katılımı kontrol edilebilir altyapıyı tarif ediyor. [ICE](https://ir.theice.com/press/news-details/2026/The-New-York-Stock-Exchange-Develops-Tokenized-Securities-Platform/default.aspx): emir eşleştirme Pillar; birden çok zincir desteği tasarımın parçası. [NYSE](https://www.nyse.com/research/insights/nyse-transfer-agent-partners): dağıtım katılımcı broker-dealer’lar üzerinden, gerekli düzenleyici onaylara bağlı. | Kurumsal mutabakat talebine sinyal. Canlı açılış, C-Chain ihracı, genel API/RPC, doğrudan retail cüzdan erişimi veya port edilebilir likidite doğrulanmadı. İlk ürünün bağımlılığı olmasın. |
| **OKXICE TSV** | [23 Kasım’da açılan](https://www.okx.com/learn/okxice-tsv-launch-going-live) ayrı OKX–ICE ortak girişimi. X Layer üzerinde Uniswap v4 AMM, izinli cüzdanlar, uygun ABD müşterileri ve KYC. [Securitize](https://investors.securitize.io/news/news-details/2026/Securitize-Serves-as-Tokenization-Provider-for-OKXICEs-Newly-Launched-247-Securities-Trading-Venue/default.aspx) dayanakla 1:1 desteklenen hakları tokenize ediyor; 113 varlık kademeli listeleme kapsamı. | Canlı emsal; Avalanche entegrasyonu değil. [SEC Innovation Exemption](https://www.sec.gov/files/34-106402-fact-sheet.pdf) geçici ve koşullu; halka açık bir zincir, AMM’nin herkese açık olduğu anlamına gelmez. Bir venue’nün 24/7 programı sürekli derin likidite garantisi değil. |
| **Dinari** | Ayrı [Avalanche L1’i DFN](https://dinari.com/blog/dinari-launches-the-dinari-financial-network-an-omni-chain-orderbook-powered-by-avalanche) ve [C-Chain dShares kataloğu](https://dinari.com/blog/dinari-expands-dshares-to-avalanche-c-chain) var. [C-Chain, 26 Kasım ağ dokümanında](https://docs.dinari.com/docs/blockchain) destekleniyor. | Bugün araştırılabilir ilk veri kaynağı. Belgelenmiş [partner API’si](https://docs.dinari.com/docs/getting-started) herkese açık, anonim veri erişimi demek değil. İşlem için uygunluk/KYC, bağlı cüzdan ve fonlama; production partner için KYB var. C-Chain’deki her varlığın her ülkede veya her seansta işleme açık olduğu çıkarılamaz. |

Hukuki haklar ihraççı ve dağıtım kanalına göre değişir. Dayanakla aynı ticker, tokenların birbirinin yerine geçebildiği anlamına gelmez. Geleneksel hisse, saklama hesabına dayanan token ve sentetik/perp ayrı kategoriler. Türkiye dâhil herhangi bir ülke için işlem erişimini varsayma; retail dağıtımdan önce sağlayıcı kapsamı ve yerel hukuk değerlendirmesi gerekir.

## 4. Nerede gerçek kullanım var?

| Gözlem | Ölçek ve kapsam | Karar etkisi |
|---|---|---|
| [RWA.xyz global tokenized stocks](https://app.rwa.xyz/stocks) | $3,77 milyar dağıtılmış değer; registry kapsamı native ve sentetik ürünler içeriyor. | Kategori büyük; Avalanche’a adreslenebilir işlem hacmi değil. |
| [RWA.xyz Dinari](https://app.rwa.xyz/platforms/dinari) | C-Chain tablosunda 774 kayıt ve yaklaşık **$14.106,60** izlenen değer; Arbitrum yaklaşık $14,5 milyon. | Listeleme genişliği ≠ dağıtım ≠ likidite. Registry, bir pool derinliği ölçümü, DFN toplamı veya Dinari bilançosu değil. |
| [Blockworks Q3](https://app.blockworks.com/report/state-of-avalanche-q3-2026) | **$9 milyon** DFN hisse/ETF alımı, **$529 milyon** Axiym settlement havuzlarının Q3 gönderim/alımı. | Farklı ölçüler. DFN alımı C-Chain swap hacmi değil; Axiym hacmi yeni ürün talebi değil ama görüşülecek gerçek ödeme operatörleri olduğunu gösteriyor. |
| [Team1 Aave güncellemesi](https://www.team1.blog/p/avalanches-latest-30-days-aave-v4) ve [USA₮ açıklaması](https://usat.io/news/usat-expands-to-avalanche-broadening-access-to-regulated-digital-dollars/) | Avalanche Aave V4 çekirdek pazarları canlı. USA₮ 18 Kasım’da Avalanche’a açıldı; aynı duyuru ayrı Aave V4 RWA Hub’ı yaklaşan ürün olarak tanımlıyor. | Canlı stablecoin ve çekirdek lending pazarı, ayrı hub’ın ya da C-Chain dShares teminatının canlı olduğunu göstermez. |

## 5. Rekabet ve sıralama

Sıra, bir sonraki doğrulama yatırımına göre; kanıtlanmış gelir sırası değil.

| Sıra | Proje | Bugünkü alternatif ve ilk engel |
|---|---|---|
| **1** | **Equity Ops:** varlık bazında entegrasyon ve risk kararı | [RWA Sonar](https://rwasonar.com/monitor.html) Solana’da benzer risk, hak, likidite ve kapalı seans izlemeyi dokümante ediyor. [LATCH](https://latchprotocol.com/) Robinhood Chain’de benzer alana giriyor; sitesinde skor ve varlık bazlı bileşenler henüz demo/geliştirme. [RWA.xyz](https://app.rwa.xyz/stocks) katalog sağlıyor. Fark sadece Avalanche filtresi değil; ekibin kendi listeleme kriterleri, kullandığı kanal ve veri kaynaklarıyla kanıtlı bir karar/uyarı akışı. Başlıca engel: yerel kullanım ve kaynak erişimi. |
| **2** | **Stablecoin Settlement Reconciliation:** tek koridorda banka–zincir–sağlayıcı mutabakatı | [BVNK](https://docs.bvnk.com/bvnk/reconciliation/reconcile-transactions) kendi kayıtlarına karşı raporlama yapıyor; [TRES](https://tres.finance/multi-source-reconciliation/) doğrudan banka, zincir ve likidite sağlayıcısı kayıtlarını eşliyor. İlk aday, bir PSP’nin belirli sağlayıcı/ERP çiftinde elle kapattığı kısmi ödeme, ücret, iade veya gecikme istisnası. Anonim kayıtlarla mevcut yönteme karşı kapanış süresi ve manuel müdahaleyi ölç; fon tutma veya transfer başlatma yok. |
| **3** | **L1 Settlement Diagnostics:** iş işleminin zincirler arası kanıtı | AvaCloud ve AvaPulse telemetri/mesaj yaşam döngüsünü kapsıyor; [ICM Trace](https://icm-trace.vercel.app/) kaynak ve hedef işlemi ilişkilendirmeyi teknik doğrulama aşamasında gösteriyor. Genel izleme değil: tek üretim akışında mesaj sonucunu iş kaydı, kullanıcı etkisi ve sorumlu ekiple eşleştir. İki uçta veri erişimi ve gerçek bir çözümsüz olay şart. |

**Şimdilik ele:** retail stock DEX, yeni ihraç platformu veya cüzdan, otomatik arbitraj, teminat vault’u ve geniş Verdant SDK. [Coin Metrics](https://coinmetrics.substack.com/p/stock-market-that-never-sleeps-inside) kendi örnekleminde $1.000 boyutta bile ortalama spread ve slippage’ın gözlenen fiyat farkını aştığını buldu. [Aave Base](https://aave.com/blog/coinbase-tokenized-stocks) ve [Ondo/Euler Ethereum](https://ondo.finance/blog/defi-adoption-of-ondo-tokenized-stocks-live) canlı teminat örnekleri; bunlar Avalanche’de aynı ihraççı, oracle veya çıkış likiditesi bulunduğunun kanıtı değil. Yeni bir lending pazarı ancak açıkça izinli transfer/tasfiye yolu, güvenilir varlık-bazlı fiyat ve stres altında çıkış likiditesi doğrulanırsa ele alınmalı.

## 6. Equity Ops: 14 günlük doğrulama

**İlk kullanıcı:** C-Chain’de bir varlık için entegrasyon kararı verecek risk veya ürün sorumlusu. Görüşme adayları: Dinari (veri ve dağıtım koşulları), Pharaoh (pazar/likidite ihtiyacı), Avalanche lending ekipleri (listeleme kararı). Bunlar ortaklık veya mevcut müşteri iddiası değil.

1. **Veri:** Üç dShare adayının C-Chain adresini ihraççı kaynağından doğrula. Her biri için seans, referans fiyat kapsamı, satış kotasyonu/likidite kanalı ve corporate action kaynağı kaydet. [Dinari fiyat dokümanı](https://docs.dinari.com/docs/pricing-quotes), referans hisse fiyatını ve bid/ask’ı ayırıyor; yalnız onchain dShares işlemleri o veri akışına dahil değil ve SIP verisi lisanslı. [Seans dokümanı](https://docs.dinari.com/docs/trading-hours) hafta sonu açık seansını sınırlı sembol ve düşük likiditeyle tanımlıyor; bunun C-Chain’e ve her varlığa uygulanacağını varsayma. [Chainlink ihraççı kataloğunda](https://docs.chain.link/data-feeds/tokenized-equity-feeds/providers) Dinari listelenmiyor; yalnız dokümana bakarak bir Dinari feed’inin mevcut veya yok olduğu sonucuna varma.
2. **Ölçüm:** Açık seans, seans dışı ve hafta sonu için gözlem topla. Ayrı göster: dayanak referans fiyatı, kaynağın zamanı, erişilebilen kanaldaki satış kotasyonu, kotasyonun büyüklüğü ve kısıtları. `$1k/$10k` kotasyonlarını yalnız kanal ölçülebiliyorsa göster. Kotasyon yoksa `bilinmiyor` veya gerekçesiyle `işleme açık değil`; son trade veya oracle değerini uygulanabilir satış fiyatı gibi kullanma. Split/temettü ve transfer kısıtı, mark fiyatının dışında ayrı kanıt gerektirir.
3. **İlk teslimat:** Bir varlık için kaynaklı listeleme raporu ve bir uyarı akışı. Örnek: “Referans fiyat son seans kapanışından; bu büyüklükte satış kotasyonu gözlenmedi.” Cüzdan bağlama, emir gönderme, custody, kişisel KYC verisi ve otomatik sermaye kararı yok. Lisans izin vermiyorsa ham veriyi yayınlama.
4. **Devam/dur:** Üç varlıkta kaynaklı gözlemler ve en az bir ekibin kendi listeleme eşiğini/paylaşılabilir geçmiş vakasını verip raporu gerçek kararında denemesi. Kaynak izni, işlem kanalı veya kullanım taahhüdü çıkmazsa hisse projesini büyütme. Ödeme alternatifi için de örnek kayıt erişimi ve tekrarlanan, maliyeti olan istisna şart. Ücret hipotezi: dashboard aboneliğinden önce, ops/risk ekibine yönelik ücretli entegrasyon pilotu.

**NYSE açılırsa ne değişir?** Takas firmasının, broker erişiminin, resmî entegrasyon yüzeyinin ve veri kullanım izninin yayınlanması yeni bir kurumsal adaptörü gündeme getirir. Bunların hiçbiri ilk deneyin ön koşulu değil. Araştırmada canlı dShares kotasyonu alınmadı ve müşteri görüşmesi yapılmadı; üçüncü taraf veri kesitleri bunların yerine geçmez.
