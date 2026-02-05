# 🇺🇸 US Leveraged/Inverse ETF 백테스트 결과

**전략:** kosdaqpi_v3 양방향 돌파 전략 (atr_channel preset)  
**기간:** 2017-01-01 ~ 2026-02-04  
**초기자금:** 10,000,000원 (레버리지 50% + 인버스 50%)  
**생성일:** 2026-02-05

---

## 📊 전체 결과 요약

- **테스트 쌍:** 85개
- **성공:** 84개
- **실패:** 1개 (MIDU/MIDZ - MIDZ 종목 미존재)
- **총 소요시간:** 약 6분 18초

---

## 🏆 Top 10 by CAGR (수익률)

| 순위 | Pair | 설명 | CAGR | MDD | Sharpe | WinRate | Trades |
|---:|------|------|------|-----|--------|---------|--------|
| 1 | **LABU/LABD** | Biotech 3x | **321.94%** | -28.41% | 0.57 | 73.7% | 463 |
| 2 | **CURE/LABD** | Healthcare 3x / Biotech Bear | **320.22%** | -32.85% | 0.55 | 73.7% | 456 |
| 3 | **PILL/LABD** | Pharma 3x / Biotech Bear | **320.22%** | -32.66% | 0.56 | 74.2% | 423 |
| 4 | **JNUG/JDST** | Jr Gold Miners 2x | **230.60%** | -16.07% | 0.74 | 70.3% | 411 |
| 5 | **GUSH/DRIP** | Oil & Gas E&P 2x | **200.61%** | -41.88% | 0.68 | 69.4% | 421 |
| 6 | **SOXL/SOXS** | Semiconductor 3x | **187.37%** | -17.97% | 2.34 | 73.5% | 446 |
| 7 | **MUU/MUD** | Micron 2x/1x | **169.95%** | -18.44% | 2.85 | 66.7% | 48 |
| 8 | **TSLL/TSLS** | Tesla 2x/1x | **158.49%** | -19.65% | 2.69 | 74.7% | 154 |
| 9 | **BRZU/BZQ** | Brazil 2x | **157.95%** | -16.91% | 0.44 | 70.3% | 377 |
| 10 | **ETHT/ETHD** | Ethereum 2x | **144.07%** | -14.96% | 3.00 | 71.1% | 45 |

---

## 📈 Top 10 by Sharpe (위험조정수익률)

| 순위 | Pair | 설명 | Sharpe | CAGR | MDD | WinRate |
|---:|------|------|--------|------|-----|---------|
| 1 | **WEBL/WEBS** | Internet 3x | **3.89** | 123.55% | -15.68% | 74.0% |
| 2 | **AIBU/AIBD** | AI & Big Data 2x | **3.65** | 67.87% | -3.97% | 77.4% |
| 3 | **BIB/BIS** | Biotech 2x | **3.17** | 53.10% | -9.84% | 72.7% |
| 4 | **URE/SRS** | Real Estate 2x | **3.14** | 36.96% | -5.68% | 72.5% |
| 5 | **RETL/TZA** | Retail 3x / Small Cap Bear | **3.06** | 102.34% | -19.51% | 75.7% |
| 6 | **ETHT/ETHD** | Ethereum 2x | **3.00** | 144.07% | -14.96% | 71.1% |
| 7 | **TQQQ/SQQQ** | NASDAQ100 3x | **2.97** | 73.43% | -17.45% | 72.9% |
| 8 | **NVDU/NVDD** | NVIDIA 2x/1x | **2.90** | 83.25% | -12.35% | 70.8% |
| 9 | **FAS/FAZ** | Financials 3x | **2.88** | 58.74% | -9.73% | 71.1% |
| 10 | **DFEN/FAZ** | Aerospace 3x / Financial Bear | **2.88** | 63.99% | -9.99% | 70.5% |

---

## 🛡️ Top 10 by 낮은 MDD (안전성)

| 순위 | Pair | 설명 | MDD | CAGR | Sharpe | WinRate |
|---:|------|------|-----|------|--------|---------|
| 1 | **AIBU/AIBD** | AI & Big Data 2x | **-3.97%** | 67.87% | 3.65 | 77.4% |
| 2 | **TYD/TYO** | 7-10Y Treasury 3x | **-5.41%** | 12.46% | 2.20 | 67.2% |
| 3 | **URE/SRS** | Real Estate 2x | **-5.68%** | 36.96% | 3.14 | 72.5% |
| 4 | **PLTU/PLTD** | Palantir 2x/1x | **-6.21%** | 75.76% | 2.52 | 69.8% |
| 5 | **UPW/SDP** | Utilities 2x | **-6.35%** | 43.72% | 2.48 | 79.1% |
| 6 | **UXI/SIJ** | Industrials 2x | **-6.51%** | 37.26% | 2.72 | 77.4% |
| 7 | **UGL/GLL** | Gold 2x | **-6.85%** | 19.89% | 1.40 | 61.4% |
| 8 | **EZJ/EWV** | Japan 2x | **-7.50%** | 10.70% | 1.30 | 66.2% |
| 9 | **METU/METD** | Meta 2x/1x | **-7.93%** | 48.49% | 2.54 | 75.0% |
| 10 | **ROM/REW** | Technology 2x | **-7.96%** | 71.23% | 2.80 | 77.4% |

---

## 🎯 추천 조합별 분류

### 💰 고수익 추구형 (CAGR 100%+)
| Pair | CAGR | MDD | Sharpe | 특징 |
|------|------|-----|--------|------|
| LABU/LABD | 321.94% | -28.41% | 0.57 | 바이오텍, 극고수익 |
| JNUG/JDST | 230.60% | -16.07% | 0.74 | 주니어 금광주 |
| GUSH/DRIP | 200.61% | -41.88% | 0.68 | 오일&가스, MDD 주의 |
| SOXL/SOXS | 187.37% | -17.97% | 2.34 | 반도체, 균형잡힌 |
| TSLL/TSLS | 158.49% | -19.65% | 2.69 | 테슬라 개별주 |
| ETHT/ETHD | 144.07% | -14.96% | 3.00 | 이더리움, 고Sharpe |
| WEBL/WEBS | 123.55% | -15.68% | 3.89 | 인터넷, 최고Sharpe |
| RETL/TZA | 102.34% | -19.51% | 3.06 | 리테일 |

### ⚖️ 균형형 (CAGR 50-100%, Sharpe 2.0+)
| Pair | CAGR | MDD | Sharpe | 특징 |
|------|------|-----|--------|------|
| NVDU/NVDD | 83.25% | -12.35% | 2.90 | NVIDIA |
| PLTU/PLTD | 75.76% | -6.21% | 2.52 | Palantir, 낮은MDD |
| TQQQ/SQQQ | 73.43% | -17.45% | 2.97 | 나스닥100 |
| TNA/TZA | 73.69% | -25.64% | 2.76 | 러셀2000 |
| ROM/REW | 71.23% | -7.96% | 2.80 | 테크 2x, 낮은MDD |
| AIBU/AIBD | 67.87% | -3.97% | 3.65 | AI, 초저MDD |
| FAS/FAZ | 58.74% | -9.73% | 2.88 | 금융 |
| BIB/BIS | 53.10% | -9.84% | 3.17 | 바이오 2x |

### 🛡️ 안정형 (MDD -10% 이내)
| Pair | CAGR | MDD | Sharpe | 특징 |
|------|------|-----|--------|------|
| AIBU/AIBD | 67.87% | -3.97% | 3.65 | **최고 안정성** |
| PLTU/PLTD | 75.76% | -6.21% | 2.52 | Palantir |
| UPW/SDP | 43.72% | -6.35% | 2.48 | 유틸리티 |
| UXI/SIJ | 37.26% | -6.51% | 2.72 | 산업재 |
| ROM/REW | 71.23% | -7.96% | 2.80 | 테크 2x |
| METU/METD | 48.49% | -7.93% | 2.54 | Meta |
| AMZU/AMZD | 40.28% | -8.24% | 2.54 | Amazon |
| FAS/FAZ | 58.74% | -9.73% | 2.88 | 금융 |

---

## 📋 전체 결과 (CAGR 순)

| # | Pair | 설명 | CAGR | MDD | Sharpe | Trades | WinRate |
|---:|------|------|------|-----|--------|--------|---------|
| 1 | LABU/LABD | Biotech 3x | 321.94% | -28.41% | 0.57 | 463 | 73.7% |
| 2 | CURE/LABD | Healthcare 3x / Biotech Bear | 320.22% | -32.85% | 0.55 | 456 | 73.7% |
| 3 | PILL/LABD | Pharma 3x / Biotech Bear | 320.22% | -32.66% | 0.56 | 423 | 74.2% |
| 4 | JNUG/JDST | Jr Gold Miners 2x | 230.60% | -16.07% | 0.74 | 411 | 70.3% |
| 5 | GUSH/DRIP | Oil & Gas E&P 2x | 200.61% | -41.88% | 0.68 | 421 | 69.4% |
| 6 | SOXL/SOXS | Semiconductor 3x | 187.37% | -17.97% | 2.34 | 446 | 73.5% |
| 7 | MUU/MUD | Micron 2x/1x | 169.95% | -18.44% | 2.85 | 48 | 66.7% |
| 8 | TSLL/TSLS | Tesla 2x/1x | 158.49% | -19.65% | 2.69 | 154 | 74.7% |
| 9 | BRZU/BZQ | Brazil 2x | 157.95% | -16.91% | 0.44 | 377 | 70.3% |
| 10 | ETHT/ETHD | Ethereum 2x | 144.07% | -14.96% | 3.00 | 45 | 71.1% |
| 11 | HIBL/HIBS | S&P500 High Beta 3x | 141.99% | -12.10% | 1.51 | 287 | 67.2% |
| 12 | DPST/FAZ | Regional Banks 3x / Financial Bear | 141.86% | -12.94% | 0.80 | 412 | 69.7% |
| 13 | NUGT/DUST | Gold Miners 2x | 133.16% | -13.98% | 1.10 | 419 | 70.6% |
| 14 | NAIL/DRV | Homebuilders 3x / Real Estate Bear | 128.03% | -17.79% | 2.86 | 465 | 72.9% |
| 15 | WEBL/WEBS | Internet 3x | 123.55% | -15.68% | 3.89 | 289 | 74.0% |
| 16 | RETL/TZA | Retail 3x / Small Cap Bear | 102.34% | -19.51% | 3.06 | 441 | 75.7% |
| 17 | ERX/ERY | Energy 2x (Direxion) | 99.63% | -26.44% | 1.02 | 440 | 71.1% |
| 18 | URAA/ERY | Uranium 2x / Energy Bear | 97.40% | -29.32% | 0.93 | 250 | 69.6% |
| 19 | TECL/TECS | Technology 3x | 95.92% | -15.49% | 1.33 | 457 | 70.9% |
| 20 | BOIL/KOLD | Natural Gas 2x | 95.53% | -18.30% | 0.99 | 331 | 68.6% |
| 21 | MEXX/EDZ | Mexico 3x / Emerging Bear | 90.03% | -26.75% | 1.16 | 343 | 70.8% |
| 22 | CWEB/YANG | China Internet 2x / China Bear | 90.04% | -25.70% | 0.77 | 305 | 68.5% |
| 23 | USD/SSG | Semiconductors 2x | 84.73% | -38.65% | 1.09 | 405 | 76.3% |
| 24 | NVDU/NVDD | NVIDIA 2x/1x | 83.25% | -12.35% | 2.90 | 106 | 70.8% |
| 25 | YINN/YANG | China 3x | 79.70% | -27.71% | 0.66 | 283 | 63.3% |
| 26 | CHAU/YANG | China A-Share 2x / China Bear | 78.08% | -28.95% | 0.62 | 243 | 63.0% |
| 27 | PLTU/PLTD | Palantir 2x/1x | 75.76% | -6.21% | 2.52 | 43 | 69.8% |
| 28 | UMDD/SMDD | MidCap400 3x (ProShares) | 75.39% | -14.29% | 2.12 | 368 | 75.3% |
| 29 | KORU/EDZ | Korea 3x / Emerging Bear | 73.87% | -27.68% | 1.11 | 318 | 66.0% |
| 30 | TNA/TZA | Russell2000 3x | 73.69% | -25.64% | 2.76 | 420 | 72.9% |
| 31 | TQQQ/SQQQ | NASDAQ100 3x | 73.43% | -17.45% | 2.97 | 424 | 72.9% |
| 32 | TPOR/TZA | Transportation 3x / Small Cap Bear | 71.45% | -26.90% | 2.56 | 395 | 74.2% |
| 33 | ROM/REW | Technology 2x | 71.23% | -7.96% | 2.80 | 412 | 77.4% |
| 34 | UTSL/TZA | Utilities 3x / Small Cap Bear | 70.79% | -24.14% | 2.70 | 426 | 76.3% |
| 35 | EURL/EDZ | Europe 3x / Emerging Bear | 70.51% | -26.67% | 1.20 | 348 | 69.0% |
| 36 | EDC/EDZ | Emerging 3x | 70.04% | -26.99% | 1.26 | 337 | 65.9% |
| 37 | INDL/EDZ | India 2x / Emerging Bear | 68.94% | -28.09% | 1.09 | 307 | 65.1% |
| 38 | UBOT/TECS | AI/Robotics 2x / Tech Bear | 68.48% | -21.60% | 0.87 | 335 | 67.2% |
| 39 | UBR/BZQ | Brazil 2x | 68.17% | -15.56% | 2.44 | 333 | 70.3% |
| 40 | DIG/DUG | Energy 2x (ProShares) | 68.11% | -35.76% | 2.45 | 407 | 71.7% |
| 41 | AIBU/AIBD | AI & Big Data 2x | 67.87% | -3.97% | 3.65 | 62 | 77.4% |
| 42 | TMF/TMV | 20+Y Treasury 3x | 65.25% | -16.86% | 0.50 | 328 | 66.5% |
| 43 | AGQ/ZSL | Silver 2x | 64.49% | -17.10% | 1.01 | 391 | 65.0% |
| 44 | DFEN/FAZ | Aerospace 3x / Financial Bear | 63.99% | -9.99% | 2.88 | 458 | 70.5% |
| 45 | AVL/AVS | Broadcom 2x/1x | 62.41% | -15.94% | 2.49 | 52 | 69.2% |
| 46 | FAS/FAZ | Financials 3x | 58.74% | -9.73% | 2.88 | 463 | 71.1% |
| 47 | DUSL/FAZ | Industrials 3x / Financial Bear | 55.40% | -9.62% | 2.48 | 392 | 72.7% |
| 48 | DRN/DRV | Real Estate 3x | 53.05% | -16.92% | 2.85 | 446 | 69.1% |
| 49 | BIB/BIS | Biotech 2x | 53.10% | -9.84% | 3.17 | 455 | 72.7% |
| 50 | QLD/QID | NASDAQ100 2x | 50.48% | -10.11% | 0.98 | 431 | 71.9% |
| 51 | NFXL/NFXS | Netflix 2x/1x | 49.79% | -11.16% | 2.24 | 57 | 73.7% |
| 52 | METU/METD | Meta 2x/1x | 48.49% | -7.93% | 2.54 | 64 | 75.0% |
| 53 | UPRO/SPXU | S&P500 3x (ProShares) | 48.20% | -41.38% | 0.64 | 410 | 67.8% |
| 54 | FNGG/SQQQ | FANG+ 2x / NASDAQ Bear | 47.06% | -15.58% | 1.90 | 285 | 70.5% |
| 55 | UYG/SKF | Financials 2x | 45.97% | -9.25% | 0.86 | 423 | 70.2% |
| 56 | GGLL/GGLS | Google 2x/1x | 45.74% | -12.53% | 2.33 | 155 | 68.4% |
| 57 | BITU/SBIT | Bitcoin 2x | 44.31% | -14.72% | 1.35 | 55 | 58.2% |
| 58 | UPW/SDP | Utilities 2x | 43.72% | -6.35% | 2.48 | 345 | 79.1% |
| 59 | UCO/SCO | Crude Oil 2x | 41.38% | -19.39% | 1.81 | 364 | 67.0% |
| 60 | AMZU/AMZD | Amazon 2x/1x | 40.28% | -8.24% | 2.54 | 142 | 65.5% |
| 61 | SPXL/SPXS | S&P500 3x (Direxion) | 39.72% | -8.13% | 2.58 | 433 | 68.4% |
| 62 | UXI/SIJ | Industrials 2x | 37.26% | -6.51% | 2.72 | 287 | 77.4% |
| 63 | URE/SRS | Real Estate 2x | 36.96% | -5.68% | 3.14 | 396 | 72.5% |
| 64 | UYM/SMN | Materials 2x | 36.08% | -15.42% | 2.21 | 360 | 74.7% |
| 65 | UWM/TWM | Russell2000 2x | 35.60% | -26.59% | 1.85 | 432 | 70.1% |
| 66 | AAPU/AAPD | Apple 2x/1x | 35.33% | -15.88% | 2.51 | 152 | 68.4% |
| 67 | UCC/SCC | Consumer Discretionary 2x | 34.56% | -9.91% | 2.65 | 239 | 74.5% |
| 68 | DDM/DXD | Dow30 2x | 32.23% | -39.85% | 0.51 | 413 | 67.1% |
| 69 | UDOW/SDOW | Dow30 3x | 32.07% | -28.19% | 1.69 | 414 | 67.4% |
| 70 | SSO/SDS | S&P500 2x | 29.60% | -31.80% | 0.57 | 417 | 65.7% |
| 71 | XPP/FXP | China 50 2x | 26.58% | -9.87% | 1.89 | 240 | 66.2% |
| 72 | RXL/RXD | Healthcare 2x | 24.93% | -34.68% | 1.66 | 323 | 74.6% |
| 73 | QQQU/QQQD | Magnificent 7 2x | 24.69% | -9.72% | 2.00 | 76 | 75.0% |
| 74 | EET/EEV | Emerging 2x | 24.14% | -13.30% | 1.94 | 298 | 64.1% |
| 75 | MSFU/MSFD | Microsoft 2x/1x | 24.07% | -12.46% | 1.95 | 159 | 72.3% |
| 76 | MVV/MZZ | MidCap400 2x | 23.48% | -40.07% | 1.30 | 352 | 72.2% |
| 77 | UGE/SZK | Consumer Staples 2x | 23.16% | -45.50% | 1.23 | 271 | 75.6% |
| 78 | UPV/EPV | Europe 2x | 20.06% | -8.48% | 1.69 | 269 | 66.5% |
| 79 | UGL/GLL | Gold 2x | 19.89% | -6.85% | 1.40 | 311 | 61.4% |
| 80 | EFO/EFU | EAFE 2x | 14.79% | -10.70% | 1.55 | 210 | 71.0% |
| 81 | TYD/TYO | 7-10Y Treasury 3x | 12.46% | -5.41% | 2.20 | 299 | 67.2% |
| 82 | UBT/TBT | 20+Y Treasury 2x | 11.52% | -17.78% | 1.35 | 321 | 63.2% |
| 83 | EZJ/EWV | Japan 2x | 10.70% | -7.50% | 1.30 | 222 | 66.2% |
| 84 | UST/PST | 7-10Y Treasury 2x | 2.59% | -7.98% | 0.72 | 281 | 63.3% |

---

## 📌 한국 KOSDAQ 전략과 비교

| 지표 | 한국 KOSDAQ | SOXL/SOXS | WEBL/WEBS | AIBU/AIBD |
|------|-------------|-----------|-----------|-----------|
| CAGR | 75.33% | 187.37% | 123.55% | 67.87% |
| MDD | -12.65% | -17.97% | -15.68% | **-3.97%** |
| Sharpe | 3.28 | 2.34 | **3.89** | **3.65** |
| WinRate | 75.5% | 73.5% | 74.0% | 77.4% |

**결론:** 미국 ETF 중에서도 한국 전략과 비슷하거나 더 좋은 성과를 내는 쌍들이 존재함.

---

## ⚠️ 주의사항

1. **과거 성과가 미래를 보장하지 않음**
2. **레버리지 ETF는 장기보유 시 손실 가능성 높음** (변동성 붕괴)
3. **실제 거래 시 슬리피지, 세금 고려 필요**
4. **일부 ETF는 거래량 낮아 유동성 주의**
5. **신규 ETF는 백테스트 기간이 짧아 신뢰도 낮음**

---

*Generated by kosdaqpi_v3 backtest system*
