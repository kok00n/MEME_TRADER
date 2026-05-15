# Meme coin trading — mapa edge'u (research v1, 2026-05-15)

Raport jest podsumowaniem researchu sieciowego z aktualnych źródeł (2025–2026 Q2). Zbiera w jednym miejscu wszystko, co może dać **rzeczywistą przewagę** w tradingu meme coinów — głównie na Solanie, bo tam toczy się ~80–90% gry. Każdy edge ma zaznaczone: co działa, dla kogo, jakie są bariery wejścia, gdzie się starzeje.

> **Główny wniosek brzmi brutalnie**: według danych Bitget/CoinGecko z 2025 r. tylko **1,4%** tokenów uruchomionych na pump.fun graduuje (osiąga $90k MC i migruje na DEX), a **~70% traderów na pump.fun jest na minusie** — w czerwcu 2025 r. udział rentownych spadł do 30,1%. Edge w meme coinach to nie "jak więcej kupować", tylko **"jak masowo odfiltrować śmieci i wejść tam, gdzie 95% rynku jeszcze nie patrzy"**.

---

## 1. Krajobraz rynku (ramy, w których szukamy edge'u)

**Launchpady (udziały dzienne, maj 2026, dane Dune `adam_tehc/memecoin-wars`)**
- **Pump.fun**: ~31 tys. tokenów/dziennie, ~80–90% rynku
- **LetsBonk**: ~370 tokenów/dziennie, ~18% udziału volumetrycznego, ale konkurencyjna jakość — 163 graduations vs 170 pump.fun przy 50% mniej launchów ([beincrypto](https://beincrypto.com/letsbonk-gains-momentum-solana-meme-coin-launchpad/))
- **Believe** (SocialFi przez X replies): 13% market share
- **Moonshot** (mobile, Apple Pay): ~23 tokenów/dziennie
- **Bags / Jup Studio**: niche

**Po graduacji**: do marca 2025 wszystko szło na Raydium. Od marca 2025 pump.fun ma własny **PumpSwap** i większość graduated tokens trafia tam ([blocmates](https://www.blocmates.com/news-posts/pump-fun-introduces-pumpswap-a-new-dex-for-graduated-token-listings)).

**Kluczowe progi pump.fun**:
- Graduacja przy MC ~$90k, do LP migruje ~$12k
- Średnia "graduation rate" w 2025: 0,7–1,8% miesięcznie ([cryptopotato](https://cryptopotato.com/solana-based-meme-coin-launchpad-pump-fun-traders-see-turnaround-in-2026-coingecko/))
- Styczeń 2026: >1% — najwyżej od lata 2025
- Wallets miesięcznie: spadek z 5,2M (maj 2025) → 1,8M (grudzień 2025) → odbicie w 2026

**Co to znaczy dla modelu**: szum w danych jest skrajny — 99% tokenów to noise. Każdy model bez agresywnego pre-filtra utopi się w fałszywych sygnałach.

---

## 2. Edge #1 — On-chain (smart money + wallet clustering)

### 2.1. Smart money tracking

**Co działa**:
- Identyfikacja portfeli z konsekwentnym, wysokim PnL na meme coinach (50–400× returns nie są rzadkie u top wallets — przykład: 0.5 SOL → 52 SOL z jednego nighta, [Solana Levelup](https://medium.com/@gemQueenx/best-solana-meme-coin-wallet-traders-for-copy-trading-insider-wallets-4353930b33b9))
- Kluczowe metryki kwalifikujące "smart money":
  - **Win rate ≥70%** (próg pop. używany przez sortowanie wallet trackerów)
  - **Realized PnL** w SOL/USD za okres 30–90 dni
  - **Early-entry timing** — średni "block lag" do peak liquidity tokena
  - **Konsekwencja** — brak luki >14 dni między udanymi tradami

**Narzędzia**:
- [Nansen Smart Money (Solana)](https://nansen.ai/solana-onchain-data) — etykiety wallet, leaderboardy
- [SolTrack](https://www.soltrack.io/) — filtruje fake signals AI
- [Solana Tracker](https://www.solanatracker.io/wallet) — real-time PnL
- [Axiom Trade Vision](https://memecointradingplatforms.com/trading-platforms/axiom-trade-review/) — leaderboards po PnL/win rate
- [Cielo](https://cielo.finance/), [GMGN](https://gmgn.ai/), [Padre](https://padre.gg/), [Arkham](https://arkhamintelligence.com/)

**Pułapka**: tzw. **"baiting"** — od 2025 znani influencerzy/insidersi celowo robią pokazowe tradów, żeby naciągnąć copy-trade boty, a potem dumpują z głównego portfela. Cytat z [Solana Levelup, Oct 2025](https://medium.com/@gemQueenx/top-best-solana-meme-coin-wallet-df07ce8a4a67): _"the 2025–2026 cycle has seen a rise in 'baiting'"_.

**Praktyczny edge dla modelu**:
- Track ≥200 walletów spełniających kryteria (~70% WR, ≥10 udanych trade'ów, PnL > X SOL w 30 dni)
- Sygnał zakupu: **≥3 niezależnych smart money** w tym samym tokenie w oknie ≤90 sekund (signal de-duplication przez wspólne źródła funding — patrz 2.3)
- Confidence weight rośnie z liczby unikalnych klastrów portfeli

### 2.2. Dev / insider wallet tracking

**Co działa**:
- Track wallet, który **stworzył już ≥1 token** który dobrze przeszedł graduację (lub odwrotnie — same rugi)
- Funding-source fingerprint: identyfikuj **CEX-deposit fingerprint** (Binance, Bybit, Coinbase deposit addresses), bridge fingerprint (Wormhole, deBridge), te same prywatne **funder wallets**

**Red flag** ([defade.org](https://defade.org/blog/how-to-spot-solana-rug-pull) — top sygnał predykcyjny): _"if the wallet that created the token has also created 5, 10, or 50 other tokens — and those tokens all died within hours or days — that's one of the strongest predictive signals available"_.

### 2.3. Wallet clustering

- Grupuj portfele po: wspólnym funderze (parent wallet), tym samym CEX deposit/withdraw, bridge timing korelacjach, identycznych gas/priority fee fingerprint
- [Bubblemaps](https://bubblemaps.io/) wizualizuje insider networks; RugCheck.xyz ma beta feature **"Insider Networks"**
- Edge: jeśli 8 z 10 top holderów dzieli wspólny funder → de facto jeden gracz → unikać tokenów albo używać tej wiedzy do timing exitu (jeśli planuje się momentum-play)

### 2.4. Bundler / sniper detection

**Bundler** to wallet, który w **tym samym bloku** co dodanie LP wprowadza skoordynowane zakupy z N portfeli. Cele: zbierać 30–40% supply przy najniższej cenie, później dumpować w organic demand.

**Sygnały do automatycznego flagowania**:
- ≥5 portfeli kupujących w tym samym pierwszym bloku, sfundowane z **tego samego źródła** ([defade.org](https://defade.org/blog/how-to-spot-solana-rug-pull))
- Top 10 holders > 30–40% supply w pierwszych 30 minut
- ≥50% volume w pierwszych 1–2 minutach to known sniper bot wallets
- Tools które tego używają od strony "atakującej" (warto znać, by je wykrywać): cicere/pumpfun-bundler, Vortex Memecoin Bundler, Smithii — wszystkie mają funkcje "stagger" mające ominąć detektory ([github](https://github.com/cicere/pumpfun-bundler))

**Praktycznie**: każdy token, który w pierwszych 60s ma >25% supply w portfelach z tego samego funder'a, **automatycznie out**.

---

## 3. Edge #2 — Social signals + narratywy

### 3.1. X/Twitter signals

**Co działa**:
- [TweetScout / Sorsa](https://tweetscout.io/) — score quality follower'ów, śledzenie mentions, integracja z BullX/Photon
- [Kaito AI](https://www.kaito.ai/) — "mindshare" rankings, monitoring sectoral narratywów
- [LunarCrush](https://lunarcrush.com/) — galactic score, social dominance
- ApeWisdom, Mobius — mention velocity

**Sygnał mocny**: gwałtowny wzrost mention velocity + udział **unikalnych autorów >X followers** (np. quality threshold 1k+ real followers, account age >6mc). **Mention count bez deduplikacji = bezużyteczny** — większość to boty.

**KOL "alpha"**:
- Po 2025: **60% projektów wspartych KOL pumpuje na starcie, 50% crashuje przez kryzys wiarygodności, 90% nie przeżywa 2 miesięcy** ([PANewsLab](https://www.panewslab.com/en/articles/iim407r01ndw))
- "Exit liquidity" problem: KOL kupuje wcześniej (przed tweetem) → shillu → dumpuje na tłum
- Edge: **track KOLs po PnL**, nie po follower count. Większość alphów ma <50k followers. Quality-weighted Twitter scoring (Tweetscout, Kaito).

### 3.2. Telegram alpha groups

- Większość ma już **inflated/leaked sygnały** — przewaga znika w sekundach
- Cytat z [Ave AI Medium](https://medium.com/coinmonks/the-power-of-telegram-alpha-call-groups-in-meme-coin-trading-2025-edition-d73645402bdd): top alpha groups dostają advance notice na launchy, ale rzeczywista przewaga = funkcja **liczby członków**
- Jeśli sygnał idzie do 5k osób równocześnie, edge w sekundach
- **Wartościowe**: track grupy → mierz reaction time → identyfikuj **leakerów** którzy systematycznie wyprzedzają (wtedy są dla Ciebie sygnałem)

### 3.3. Narrative trading framework

Każdy bullrun w meme coinach to **rotacja sektorów**. Sekwencja z 2024–2026:
- Dogs/Cats (BONK, WIF, POPCAT) → AI Memes (FARTCOIN, GOATSEUS) → AI Agents (VIRTUAL, AI16Z, ARC) → Politics (TRUMP, MELANIA) → "Movements" (SPX6900, MOG) → cykle się rotują

**Dane CoinGecko Q1 2025**: udział uwagi AI Tokens 35,7% > Memecoins 27,1%. AI Agents narrative cap +7000% w 3mc, +75% w 30 dni vs memes -25% ([Mexc](https://www.mexc.com/news/opinion-ai-agents-take-over-memecoin-and-enter-a-super-cycle/647)).

**Murad's Supercycle Thesis** ([Nansen research](https://nansen.ai/blog), [Gate Wiki](https://www.gate.com/crypto-wiki/article/murad-s-meme-coin-supercycle-betting-on-cult-coins-for-epic-gains)):
- Tylko **ETH/SOL** (established chains)
- Minimum **6 miesięcy on-chain history**
- "Cult-like" community z trwałym engagement (nie tylko launch hype)
- Tagging po kategoriach: Movements, Masculinity, Culture, Frogs, Cats, Schizoid, Phrases, Countries
- Top picks: SPX, GIGA, MOG, APU, POPCAT
- Predykcja: ~20 wybranych projektów osiągnie $1B+ MC

**Praktyczny edge** dla modelu:
- **Sector flow** monitoring: jeśli AI Agents sektor pompuje +20% w 24h, prawdopodobieństwo że "second-tier AI agent token" pumpnie rośnie 3–5×
- Filtruj tokeny **na poziomie kategorii**, alokuj wewnątrz aktywnego sektora
- Pre-filtruj "cult coins" (Murad-style) jako swing positions ≥30 dni, snipingi jako oddzielny bucket

### 3.4. Bot detection w social

Większość mention countu to farmy. Heurystyki:
- Account age <30 dni → -75% weight
- Follower:following >1:5 → -50% weight
- Tweet history < 50 → -50% weight
- TweetScout score <50 → wyklucz

---

## 4. Edge #3 — Microstructure (launch mechanics + sniping)

### 4.1. Pump.fun mechanics

- **Bonding curve**: exponential, koszt przesunięcia ceny rośnie nieliniowo. Wczesne wejście (pierwsze sekundy) ma asymetryczny payoff, ale konkuruje z botami.
- **Threshold migracji**: $90k MC → graduates → $12k LP do PumpSwap/Raydium
- **Sweet spot** według doświadczonych traderów: tokeny w przedziale MC **$30k–$70k**, jeśli mają realny social signal (już posprzątane ze snipers).

### 4.2. Sniping strategies (co działa, co nie)

**Co działa w 2026**:
1. **Migration sniping** — moment przejścia z bonding curve na PumpSwap. Cena się resetuje na AMM, częsty volatility-spike → arbitrage. Wymaga sub-50ms latency (Yellowstone gRPC).
2. **Smart-money confirmation snipe** — czekaj na N portfeli z whitelist'y → wbij się natychmiast → trailing stop
3. **Post-pump retracement** — kupuj na 50–70% retracement od ATH meme tokenów, które przeżyły min. 24h z holderem distribution healthy

**Co przestało działać**:
- Random "speed game" first-30s buy: według [jump_bit Medium](https://medium.com/@jump_bit/making-money-on-pump-fun-the-complete-insiders-guide-to-every-strategy-2025-5dd121cfa74d), oczekiwany loss rate **70–80% nawet dla wytrenowanych snipers**
- Naive copy-trading bez baiting filter (patrz 2.1)

### 4.3. MEV + Jito bundles

- Jito ma ~95% Solana stake (~early 2026), [QuickNode blog](https://blog.quicknode.com/solana-mev-economics-jito-bundles-liquid-staking-guide/)
- MEV revenue 2025: $720M, Jito Q3 2025: $4,7M fees
- W meme coin launchach średnia tip = **1,2 SOL/tx**, top traders płacą **3,7 SOL/tx** na high-value snipe ([QuickNode](https://blog.quicknode.com/solana-mev-economics-jito-bundles-liquid-staking-guide/))
- ReadySwap: 80% retail tip volume podczas meme launches, pre-set tips 0,1–3 SOL
- **Edge dla retail**: priority fees + Jito bundles MUSZĄ być dynamicznie liczone wzg. tokena. Statyczne tipy = przegrywanie.

### 4.4. Latency

Standard WebSocket: 100–300ms. **Yellowstone gRPC (Helius/Triton)**: <50ms. ([Chainstack](https://chainstack.com/how-to-use-the-solana-geyser-plugin-to-stream-data-with-yellowstone-grpc/))

W meme coin sniping **1–2 sekundy = 3× markup** — bez gRPC nie ma sensu konkurować z botami pierwszej linii. To **bariera kosztowa: dedicated RPC ~$300–$2000/mc**.

---

## 5. Edge #4 — Quantitative screening (filtry, progi)

### 5.1. Optymalne filtry BullX/Photon (publikowane przez doświadczonych traderów, [BitDegree](https://www.bitdegree.org/crypto/best-meme-coin-trading-tools))

- **Liquidity**: ≥$10k
- **Market cap**: $10k–$1M
- **Pair age**: max 24h
- **24h buys**: ≥200
- **24h sells**: ≥100
- **5-min transactions**: ≥20
- **Dev holdings**: 0–7%
- **Snipers**: 0–3
- **Bot holders**: <18%

### 5.2. Liquidity & volume

- **Minimum dla rozważenia tokena**: 10 SOL LP (~$2k+ przy SOL=$200)
- **Volume/MC ratio** — zdrowy: 0,3–3 (poniżej martwy, powyżej manipulacja)
- **Buy/Sell ratio** — early phase 1,5–2,5 to organic; >5 = pump trap; <0,7 = distribution

### 5.3. Holder distribution

- **Top 10 holders** (excl. LP, program accounts) > 30–40% = red flag
- **Holder count growth** — >5 unique holders/min w pierwszych 10 min = organic
- **Gini coefficient** — pre-graduation < 0,85 = ok

### 5.4. Time-of-day patterns

- US session (15:00–22:00 UTC): peak launches, peak volume → największa konkurencja snipers, ale najwięcej exit liquidity
- Asia session (00:00–08:00 UTC): mniej kompetycji, mniejsze pumpy, lepszy edge w small-cap memach
- Weekendy: niższy volume, więcej rugów ("dev wallet sweep weekend")

### 5.5. Survivorship statistics (krytyczne dla risk:reward)

- ~1,4% tokenów graduuje
- Z graduated: ~10–20% osiąga $1M MC, ~2–3% osiąga $10M MC, <0,5% osiąga $100M MC ([CoinGecko Memecoin Report 2025](https://assets.coingecko.com/reports/2025/CoinGecko-2025-State-of-Memecoins-Report.pdf), [Bitget](https://www.bitget.com/news/detail/12560604161427))
- **Mediana czasu od launch do peak MC**: 6–18h dla pump.fun memes
- **Mediana czasu od peak do -90%**: 24–72h
- Tylko **3% userów pump.fun zarobiło >$1000** (Bitget research)

**Wniosek**: bez selektywności pre-filter < 1% szans na zysk. Z dobrym pre-filterem (smart money + low concentration + healthy holders) prawdopodobieństwo rośnie do ~10–20% — czyli nadal trzeba mieć asymmetric R:R (min. 5:1).

---

## 6. Edge #5 — Risk / rug detection (negatywny edge, krytyczny)

**Top 10 red flagów do auto-rejection** ([defade.org](https://defade.org/blog/how-to-spot-solana-rug-pull), [RugCheck.xyz](https://rugcheck.xyz/), [solanatracker](https://www.solanatracker.io/rugcheck)):

1. **Mint authority aktywne** — może mintować dowolnie. **Auto-out**.
2. **Freeze authority aktywne** — może zamrozić Twój wallet. **Auto-out**, chyba że jest to Token-2022 z udokumentowanym wykorzystaniem.
3. **Top 10 holders >30–40% supply** (excl. LP, programs) — **Auto-out**.
4. **LP niezburned ani locked** — **Auto-out**. Weryfikacja: LP tokens powinny iść do `1nc1nerator11111111111111111111111111111111` lub Streamflow/Team Finance lock contract.
5. **5+ buyerów z tego samego funder'a w pierwszym bloku** — bundling, **Auto-out**.
6. **Dev wallet stworzył wcześniej ≥5 tokenów które padły w godziny/dni** — **Auto-out**.
7. **Dev wallet sprzedaje >20–30% allocation w pierwszej godzinie** — **Auto-out**.
8. **Sniper bots >50% volume w pierwszej minucie** — wysokie ryzyko.
9. **Brak/fake social presence** — soft penalty (combine z innymi).
10. **High composite rug score** ([RugCheck](https://rugcheck.xyz/), [Solsniffer](https://solsniffer.com/), [GoPlus](https://gopluslabs.io/)) — automatic gate.

**Token-2022 nowe ryzyka** (Solana, [defade.org](https://defade.org/blog/how-to-spot-solana-rug-pull)):
- Transfer hooks (custom logic on every transfer — może blokować exits)
- Transfer fees (taxes — ETH-style)
- Account freeze
- Permanent delegate
- → Flag każdy Token-2022 i dodatkowo waliduj scope.

**Heurystyka**: w meme coin trade z założenia eliminujesz 95–99% tokenów. Pozostałe 1–5% to twoja "fishing pond" — z nich dopiero szukasz edge'u pozytywnego.

---

## 7. Stack technologiczny — co kupić, co zbudować

### 7.1. Data layer

| Provider | Zastosowanie | Cena | Latency |
|---|---|---|---|
| [Helius RPC + Yellowstone gRPC](https://www.helius.dev/solana-grpc) | Real-time tx streaming, parsed transactions, webhooks | $99–$5000+/mc | <50ms |
| [QuickNode Yellowstone gRPC](https://www.quicknode.com/docs/solana/yellowstone-grpc/overview) | Alternatywa do Helius | $49–$2500+/mc | <50ms |
| [Triton One](https://triton.one/) | Geyser plugins (oryginalny producent Yellowstone) | $1000+/mc | <30ms |
| [Bitquery](https://bitquery.io/) | GraphQL DEX trades, OHLCV, historyczne | $99–$1500/mc | seconds (nie do snipingu) |
| [Birdeye API](https://docs.birdeye.so/) | Token data, OHLCV, holders | $99–$999/mc | <1s |
| [DexScreener API](https://docs.dexscreener.com/) | Pairs, charts (limited free) | free + premium | <5s |
| [Helius Webhooks](https://www.helius.dev/) | Wallet alerts, mint/swap subscribers | included w RPC | <2s |

**Minimal stack do snipingu**: Helius dedicated + Yellowstone gRPC (~$500–$1000/mc) + Birdeye API (~$300/mc).

### 7.2. Wallet analytics

| Tool | Use case | Cena |
|---|---|---|
| [Nansen](https://nansen.ai/) | Smart Money labels, sectoral views | $150–$1800/mc |
| [Cielo](https://cielo.finance/) | Wallet feed, alerts, copy-trade | free + premium |
| [GMGN.ai](https://gmgn.ai/) | Wallet leaderboards, signals, web UI | freemium |
| [Arkham](https://www.arkm.com/) | Entity clustering, deep dives | freemium |
| [Bubblemaps](https://bubblemaps.io/) | Insider network visualization | freemium |

### 7.3. Trading terminals (i ich API/webhooks)

| Terminal | Fee | Plus | Minus |
|---|---|---|---|
| [BullX](https://bullx.io/) | 1% (0,9% z kodem) | Custom screener, limit orders | brak public API |
| [Photon](https://photon-sol.tinyastro.io/) | 1% | Memescope, prosty UI | brak public API |
| [Axiom](https://axiom.trade/) | 0,7–0,9% | MEV-resistant, perps via Hyperliquid, wallet analytics | brak public API |
| [GMGN](https://gmgn.ai/) | 1% | Telegram bot, signal feed | rate-limited |
| [Trojan](https://trojan.app/) | 1% | TG bot, copy trade | przedrugowy ekosystem |
| [Bonkbot](https://t.me/bonkbot_bot) | 1% | popularny TG | mniej zaawansowany |

**Wszystkie liczące się terminale są closed-source bez public API** — jeśli budujesz model, **najprawdopodobniej musisz sygnować transakcje samodzielnie** (Solana web3.js / Rust). Większość terminali służy tylko do execution, sygnał generujesz osobno.

### 7.4. Twitter/X & social

| Tool | Use case | Cena |
|---|---|---|
| [TweetScout / Sorsa](https://tweetscout.io/) | Quality follower score, top KOL tracking | freemium |
| [Kaito AI](https://www.kaito.ai/) | Narrative mindshare, sectoral signals | enterprise (?) |
| [LunarCrush](https://lunarcrush.com/) | Galactic score, social dominance | $24+/mc |
| [ApeWisdom](https://apewisdom.io/) | Reddit/4chan mentions | free |
| Oficjalny X API | Direct tweet/mention scraping | $200–$5000/mc |
| Scrapery (twscrape, nitter clones) | Tania alternatywa | dev-effort |

### 7.5. Backtesting / historical data

- [Dune Analytics](https://dune.com/) — SQL na blockchainie, świetne do sectoral patterns
- [Flipside Crypto](https://flipsidecrypto.xyz/) — free SQL
- [Allium](https://www.allium.so/) — enterprise data
- Pump.fun full history: dostępne przez Bitquery i Helius backfill (ale drogie)
- **GitHub** ([HZCX404/memecoin-trading-bots](https://github.com/HZCX404/memecoin-trading-bots)) — przykładowe bot suites Rust/TS

### 7.6. Rekomendowane budżety (orientacyjnie)

| Skala | Stack koszt | Realistic edge |
|---|---|---|
| **Mały** (<$10k bankroll) | $0–$100/mc (DexScreener free, Cielo free, manual + signal copy) | Slow copy-trade smart money, niche narratywy |
| **Średni** ($10k–$100k) | $300–$1500/mc (Helius + Birdeye + Nansen + jeden TG bot) | Bot na wallet feed + filters + sectoral screener |
| **Duży** (>$100k) | $2000–$10000+/mc (dedicated Yellowstone, własna infra, scrapery Twitter) | Full sniping + MEV bundles + automated narrative detection |

---

## 8. Co realnie **nie** jest edge'em (mit/przereklamowane)

- **Sentiment analysis NLP "klasyczne"** — boty wykrywa się trywialnie, klasyczne SA daje noise. Edge daje mention velocity z quality-weighted authors, nie sentiment polarity.
- **"Bezpieczne" tokeny z białą księgą** — to nie meme coin space, to slow rug w eleganckim opakowaniu.
- **Naive copy trading bez clustering + baiting filter** — patrz 2.1.
- **Random pump.fun launches < 30s** — 70–80% loss rate nawet dla skilled snipers.
- **Influencer calls z TG/Discord/X bez weryfikacji entry vs call time** — w 90% przypadków jesteś exit liquidity.
- **Indicators techniczne (RSI/MACD)** na 1-min charcie meme tokena — szum, brak base rate.

---

## 9. Edge ranking (subiektywny, do prioritetyzacji w modelu)

Każdy edge z perspektywy: trudność implementacji × konkurencja × edge persistence (jak długo działa).

| # | Edge | Trudność | Konkurencja | Persistence | Score |
|---|---|---|---|---|---|
| 1 | **Multi-cluster smart money consensus** (3+ niezależnych klastrów kupuje równocześnie) | High | Medium | Long | ⭐⭐⭐⭐⭐ |
| 2 | **Aggressive rug/risk pre-filter** (auto-out 95% tokenów) | Medium | Low (each builds own) | Long | ⭐⭐⭐⭐⭐ |
| 3 | **Sectoral narrative rotation** (pre-filter po aktywnym sektorze) | Medium | Low–Med | Medium | ⭐⭐⭐⭐ |
| 4 | **Quality-weighted Twitter velocity** (Tweetscout / Kaito + bot-filter) | Med-High | High | Medium | ⭐⭐⭐⭐ |
| 5 | **Migration sniping** (bonding curve → PumpSwap moment) | Very High (latency, MEV) | Very High | Short (boty łapią) | ⭐⭐⭐ |
| 6 | **Dev wallet history filter** | Low | Low (mało kto robi) | Long | ⭐⭐⭐⭐ |
| 7 | **Bundler detection** | Medium | Med | Long | ⭐⭐⭐⭐ |
| 8 | **Cult coin swing (Murad-style)** ≥30d holds | Low (selektywność) | Low | Cycle-dependent | ⭐⭐⭐ |
| 9 | **Holder concentration + LP burn + authority revoke composite gate** | Low | Low | Long | ⭐⭐⭐⭐ |
| 10 | **Post-graduation pullback buy** (-50–70% from ATH, filter healthy holders) | Medium | Med | Medium | ⭐⭐⭐ |

**Najlepszy stosunek wysiłek/edge dla średniej skali**:
- ⭐⭐⭐⭐⭐ #1 + #2 = **fundament każdego modelu**. Bez tego cała reszta nie ma znaczenia, bo szum zabije sygnał.
- ⭐⭐⭐⭐ #3 + #6 + #7 + #9 = **drugi krąg filtrów** (każdy łatwy do implementacji, każdy mocno odsiewa).
- ⭐⭐⭐ #8 + #10 = **swing layer**, niska konkurencja, dobrze pasuje do mniejszych kont.

---

## 10. Cztery realistyczne archetypy modelu / bota

Na bazie tego co działa, mamy 4 sensowne kierunki — różniące się latencyją, skalą, kapitałem i risk profile.

### A. **Smart-money consensus sniper** (high effort, high reward)
- Cel: snipe momentu, w którym 3+ smart money wallets z niezależnych klastrów wchodzi w nowy token
- Stack: Yellowstone gRPC + wallet whitelist (200–500 wallets) + risk filter + Jito bundle execution
- Bankroll: $20k+ (latency cost + slippage)
- Win rate target: 30–40%, R:R 5–10×
- Najtrudniejsza część: utrzymanie aktualnej whitelist + baiting detection

### B. **Narrative + filter swing bot** (medium effort, medium reward)
- Cel: monitoruj aktywne sektory (AI agents, dogs, politics), filtruj kandydatów po holder + risk gates, kup 5–20 pozycji w aktywnym sektorze, trzymaj 1–14 dni
- Stack: Birdeye + Helius webhooks + Tweetscout/Kaito + RugCheck
- Bankroll: $5k+
- Win rate: 25–40%, R:R 3–5×
- Plus: niska latencja-wymagająca, można robić półautomatycznie

### C. **Risk-filter screener + manual confirmation** (low effort, learning)
- Cel: zautomatyzowany screener, który raz na N minut przesiewa wszystkie nowe tokeny przez 10 hard gates (rug detection) + sortuje po composite scoring (volume×holders×smart-money-overlap)
- Manual decyzja na ostatnim kroku
- Stack: Birdeye + Cielo + RugCheck + własny scorer
- Bankroll: dowolny
- Plus: zero-MEV, brak presji latency, edukacyjne, świetny pierwszy projekt
- Minus: nadal trzeba klikać exit

### D. **Cult coin systematic accumulation** (lowest effort, longest horizon)
- Cel: lista ~30 "Murad-style" tokenów (≥6mc, healthy holders, low rug score, cult community), systematyczne DCA + sectoral rotation, hold 30–180 dni
- Stack: minimalny — Birdeye + DexScreener + manual review raz w tygodniu
- Bankroll: dowolny
- R:R: 2–10× rocznie z drawdownami 50–80% w między czasie
- Najbliższy "investing" niż "trading"

---

## 11. Najważniejsze otwarte pytania (zanim cokolwiek budujemy)

1. **Latency tier**: czy stać Cię na dedicated Yellowstone gRPC i Jito bundles (~$500–2000/mc)? Jeśli nie — archetyp A jest niemożliwy, ale B/C/D ok.
2. **Bankroll**: jaka skala kapitału? <$10k = D/C; $10k–$100k = B/C; >$100k = A/B.
3. **Czas dziennie**: chcesz model w pełni autonomiczny czy z manual confirmation? (Determinuje, ile RM trzeba zakodować.)
4. **Język**: TypeScript (najszybciej do MVP), Rust (najszybsze signing, droga krzywa nauki), Python (najlepszy do feature engineering + ML, gorszy do signing, ale można delegować execution).
5. **Cel R:R**: czy chcesz high-frequency 30% WR z 5× R:R (sniping/momentum), czy 60% WR z 1,5× R:R (swing/narrative), czy 20% WR z 10× R:R (cult-coin lottery)? **To decyduje wszystko inne**.

---

## Bibliografia (selektywna, ranked by usefulness)

**Najmocniejsze źródła**:
- [Defade — 10 Red Flags do detekcji rug pulls (Solana)](https://defade.org/blog/how-to-spot-solana-rug-pull)
- [Bitget — Real pump.fun data (1,4% graduation, 3% userów >$1000)](https://www.bitget.com/news/detail/12560604161427)
- [CoinGecko — 2025 State of Memecoins Report (PDF)](https://assets.coingecko.com/reports/2025/CoinGecko-2025-State-of-Memecoins-Report.pdf)
- [QuickNode — Solana MEV economics, Jito tips](https://blog.quicknode.com/solana-mev-economics-jito-bundles-liquid-staking-guide/)
- [Helius — Yellowstone gRPC docs](https://www.helius.dev/docs/grpc)
- [Solana Levelup — Smart wallet copy trading + baiting risk](https://medium.com/@gemQueenx/best-solana-meme-coin-wallet-traders-for-copy-trading-insider-wallets-4353930b33b9)
- [Nansen — Memecoin Supercycle research](https://nansen.ai/blog)
- [Dune — adam_tehc/memecoin-wars](https://dune.com/adam_tehc/memecoin-wars)
- [Cryptopotato — Pump.fun 2026 recovery](https://cryptopotato.com/solana-based-meme-coin-launchpad-pump-fun-traders-see-turnaround-in-2026-coingecko/)
- [BeInCrypto — LetsBONK vs Pump.fun](https://beincrypto.com/letsbonk-gains-momentum-solana-meme-coin-launchpad/)

**Pomocnicze**:
- [BitDegree — Best meme coin trading tools 2026](https://www.bitdegree.org/crypto/best-meme-coin-trading-tools)
- [Memecoin Trading Platforms — Axiom review](https://memecointradingplatforms.com/trading-platforms/axiom-trade-review/)
- [PANewsLab — 15 Crypto KOLs 2025](https://www.panewslab.com/en/articles/iim407r01ndw)
- [Murad Supercycle — Gate Wiki](https://www.gate.com/crypto-wiki/article/murad-s-meme-coin-supercycle-betting-on-cult-coins-for-epic-gains)
- [Particle Network — Late into the Memecoin Supercycle](https://blog.particle.network/late-into-the-memecoin-supercycle-web3s-shifting-value-scale-in-2025/)
- [Cryptoslate — Memecoin Hall of Shame 2025](https://cryptoslate.com/the-memecoin-hall-of-shame-10-tokens-that-defined-2025-wildest-trades/)
- [Crowdfund Insider — Memes & AI narrative interest 2025](https://www.crowdfundinsider.com/2025/12/256317-meme-coins-and-ai-capture-growing-crypto-narrative-interest-in-2025-report-reveals/)
- [Chainstack — Yellowstone gRPC setup](https://chainstack.com/how-to-use-the-solana-geyser-plugin-to-stream-data-with-yellowstone-grpc/)
- [Blockchain Bob — Alpha Filter Framework (qualitative only)](https://www.blockchainbob.com/the-boring-memecoin-strategy-that-quietly-prints-100k-per-month-the-alpha-filter-framework-explained/)
- [jump_bit Medium — pump.fun insider strategies](https://medium.com/@jump_bit/making-money-on-pump-fun-the-complete-insiders-guide-to-every-strategy-2025-5dd121cfa74d)
- [RugCheck.xyz](https://rugcheck.xyz/)
- [Solsniffer](https://solsniffer.com/) / [GoPlus](https://gopluslabs.io/)

---

## Następny krok

Przy najbliższej sesji odpowiedz na 5 pytań z §11, a wybiorę 1–2 archetypy z §10 jako "ścieżkę MVP" i zaproponuję plan implementacji (komponenty, języki, źródła danych, kolejność prac).
