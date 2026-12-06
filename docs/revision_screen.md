# 이익 예상치 상향 스크리너

최신 시도: 2026-12-06 16:36 KST · 상태 **정상** · 마지막 완전 정상 결과: 2026-12-06 16:36 KST

|단계|요청|정상|자료 부족|실패|미시도|
|---|---|---|---|---|---|
|상장 목록(SEC)|1|1|0|0|0|
|Yahoo 접속|1|1|0|0|0|
|시세 일괄 조회|7585|7585|0|0|0|
|EPS 예상치|3151|2396|755|0|0|
|업종(후보)|114|114|0|0|0|
|주가 비교(상위)|32|32|0|0|0|

증권사들이 **내년(다음 회계연도) EPS 예상치**를 최근 90일 동안 얼마나 올렸는지 본다. 내년에 흑자이고, 최근 30일에도 오르고, 올린 증권사가 내린 곳보다 많은 회사만 남긴다.

- **A. 이익 규모 대비 상향:** 예상 EPS 증가분을 주가로 나눈 값(이익수익률 변화, %p). 정유·철강처럼 주가가 이익에 비해 싼 업종에서 크게 나온다.
- **B. 성장률 상향:** 90일 전 예상 대비 증가율. 90일 전에도 주당 $0.25 이상 흑자였던 회사만 본다.
- **주가 90일**은 같은 기간 정규장 종가 변화(Yahoo chart close: split-adjusted, not dividend-adjusted)다. **PER 변화**가 음수면 주가가 EPS 예상 증가를 덜 따라갔다는 뜻이며 저평가의 증거는 아니다. 기간 중 액면분할이 있으면 PER 변화를 산출하지 않는다.
- 7·30·60·90일 전 값은 Yahoo가 제공한 수치다(회계기준 미표시). 우리 원장(metric_log)의 과거 관측으로 쓰지 않는다. 과거 값의 대상 기간이 지금과 같은지는 제공자 자료로 확인할 수 없다.
- 추적 추천이나 매수 추천이 아니다. 후보를 좁히는 첫 단계다.

## 여러 회사가 동시에 상향되는 업종

같은 업종에서 3곳 이상이 동시에 후보에 오르면 업종 전체의 이익 환경이 바뀌는 중일 수 있다.

- **Oil & Gas E&P** 11곳: COP, EOG, OXY, PR, OVV, APA, CHRD, CRGY, TALO, REPX, FTW
- **Semiconductors** 9곳: NVDA, SKHY, MRVL, MPWR, UMC, CBRS, SWKS, SMTC, LASR
- **Oil & Gas Midstream** 8곳: LNG, VG, CQP, FRO, CMBT, INSW, STNG, DHT
- **Oil & Gas Integrated** 7곳: XOM, CVX, SHEL, TTE, BP, EQNR, CVE
- **Software - Application** 6곳: MSTR, U, MNDY, SMWB, SPT, CRNC
- **Communication Equipment** 4곳: HPE, LITE, VIAV, HLIT
- **Steel** 4곳: NUE, STLD, RS, CLF
- **Computer Hardware** 3곳: DELL, P, SMCI
- **Electronic Components** 3곳: FLEX, CLS, SANM
- **Electronics & Computer Distribution** 3곳: SNX, ARW, AVT
- **Oil & Gas Drilling** 3곳: PTEN, HP, NBR
- **Specialty Chemicals** 3곳: CLMT, ASPN, GEVO
- **Marine Shipping** 3곳: NMM, SB, SHIP
- **Banks - Regional** 3곳: HBT, BSVN, BWFG

## A. 이익 규모 대비 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CVI|Oil & Gas Refining & Marketing|$3.5B|$2.19 → $8.02|+266%|+18.47%p|4/0|-29%|-81%|예|
|2|MSTR|Software - Application|$27.4B|$13.83 → $24.07|+74%|+15.91%p|3/2|-55%|-74%|-|
|3|CLF|Steel|$6.8B|$0.63 → $2.21|+251%|+13.27%p|1/0|-5%|-73%|예|
|4|DK|Oil & Gas Refining & Marketing|$3.4B|$4.49 → $11.54|+157%|+12.51%p|6/3|-22%|-70%|-|
|5|FTW|Oil & Gas E&P|$323M|$-0.59 → $0.54|적자→흑자|+10.99%p|3/0|-2%|미산출|-|
|6|REPX|Oil & Gas E&P|$870M|$7.89 → $11.94|+51%|+10.29%p|4/0|-6%|-38%|예|
|7|CRGY|Oil & Gas E&P|$5.1B|$2.18 → $3.05|+40%|+8.23%p|8/3|-24%|-45%|-|
|8|DHT|Oil & Gas Midstream|$3.5B|$1.88 → $3.35|+78%|+6.67%p|6/0|+5%|-41%|예|
|9|SMCI|Computer Hardware|$16.2B|$5.33 → $6.95|+30%|+6.60%p|17/0|-38%|-52%|예|
|10|AMC|Entertainment|$2.9B|$-0.12 → $0.09|적자→흑자|+6.54%p|1/0|+24%|미산출|예|
|11|SATL|Aerospace & Defense|$374M|$-0.03 → $0.12|적자→흑자|+6.35%p|3/0|-48%|미산출|예|
|12|FRO|Oil & Gas Midstream|$10.8B|$4.36 → $7.26|+66%|+6.00%p|2/1|+5%|-37%|예|
|13|GPRE|Chemicals|$879M|$1.56 → $2.28|+46%|+5.75%p|2/1|-20%|-45%|-|
|14|VG|Oil & Gas Midstream|$30.8B|$1.00 → $1.69|+70%|+5.68%p|7/0|-15%|-50%|예|
|15|AVT|Electronics & Computer Distribution|$6.3B|$10.40 → $14.65|+41%|+5.52%p|3/0|-16%|-41%|예|
|16|SKHY|Semiconductors|$933.1B|$33.80 → $40.44|+20%|+5.02%p|5/0|-25%|-38%|-|
|17|SHIP|Marine Shipping|$359M|$2.54 → $3.37|+32%|+4.99%p|1/0|-12%|-34%|-|
|18|NMM|Marine Shipping|$2.5B|$17.40 → $21.48|+24%|+4.69%p|1/0|-6%|-24%|예|
|19|BUR|Asset Management|$808M|$0.54 → $0.69|+28%|+4.11%p|1/0|-15%|-34%|-|
|20|EQNR|Oil & Gas Integrated|$93.8B|$3.66 → $5.27|+44%|+4.05%p|5/1|-6%|-34%|예|

## B. 성장률 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CVI|Oil & Gas Refining & Marketing|$3.5B|$2.19 → $8.02|+266%|+18.47%p|4/0|-29%|-81%|예|
|2|CLF|Steel|$6.8B|$0.63 → $2.21|+251%|+13.27%p|1/0|-5%|-73%|예|
|3|GKOS|Medical Devices|$15.8B|$0.50 → $1.41|+179%|+0.34%p|13/0|+50%|-46%|예|
|4|DK|Oil & Gas Refining & Marketing|$3.4B|$4.49 → $11.54|+157%|+12.51%p|6/3|-22%|-70%|-|
|5|SPCX|Aerospace & Defense|$1792.8B|$1.78 → $4.34|+144%|+1.94%p|20/1|-11%|-63%|예|
|6|BXDC|REIT - Specialty|$1.6B|$0.49 → $1.11|+126%|+3.98%p|2/0|-24%|-66%|-|
|7|SEI|Oil & Gas Equipment & Services|$7.3B|$1.86 → $4.07|+119%|+3.04%p|5/2|+32%|-40%|-|
|8|DHT|Oil & Gas Midstream|$3.5B|$1.88 → $3.35|+78%|+6.67%p|6/0|+5%|-41%|예|
|9|MSTR|Software - Application|$27.4B|$13.83 → $24.07|+74%|+15.91%p|3/2|-55%|-74%|-|
|10|CBRL|Restaurants|$1.7B|$1.68 → $2.91|+73%|+1.64%p|2/0|+37%|-21%|예|
|11|MMED|Medical Instruments & Supplies|$5.2B|$0.65 → $1.12|+72%|+2.52%p|8/0|-21%|-54%|-|
|12|VG|Oil & Gas Midstream|$30.8B|$1.00 → $1.69|+70%|+5.68%p|7/0|-15%|-50%|예|
|13|FRO|Oil & Gas Midstream|$10.8B|$4.36 → $7.26|+66%|+6.00%p|2/1|+5%|-37%|예|
|14|CODI|Conglomerates|$1.1B|$0.55 → $0.90|+62%|+2.40%p|3/0|+23%|-24%|-|
|15|PTEN|Oil & Gas Drilling|$4.2B|$0.29 → $0.47|+61%|+1.61%p|7/0|-10%|-44%|-|
|16|CHRD|Oil & Gas E&P|$6.8B|$14.15 → $21.68|+53%|+5.90%p|15/2|-13%|-43%|예|
|17|REPX|Oil & Gas E&P|$870M|$7.89 → $11.94|+51%|+10.29%p|4/0|-6%|-38%|예|
|18|U|Software - Application|$22.2B|$1.74 → $2.62|+50%|+1.75%p|15/0|+20%|-20%|-|
|19|CLMT|Specialty Chemicals|$2.8B|$2.19 → $3.28|+50%|+3.40%p|4/1|-39%|-60%|-|
|20|CBRS|Semiconductors|$25.6B|$1.27 → $1.86|+46%|+0.55%p|9/0|-50%|-66%|예|

전체 결과: `data/processed/revision_screen/20261206T073609Z_47623573296-1.json.gz`
