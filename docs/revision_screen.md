# 이익 예상치 상향 스크리너

최신 시도: 2026-12-09 20:40 KST · 상태 **정상** · 마지막 완전 정상 결과: 2026-12-09 20:40 KST

|단계|요청|정상|자료 부족|실패|미시도|
|---|---|---|---|---|---|
|상장 목록(SEC)|1|1|0|0|0|
|Yahoo 접속|1|1|0|0|0|
|시세 일괄 조회|7581|7581|0|0|0|
|EPS 예상치|3131|2377|754|0|0|
|업종(후보)|111|111|0|0|0|
|주가 비교(상위)|32|32|0|0|0|

증권사들이 **내년(다음 회계연도) EPS 예상치**를 최근 90일 동안 얼마나 올렸는지 본다. 내년에 흑자이고, 최근 30일에도 오르고, 올린 증권사가 내린 곳보다 많은 회사만 남긴다.

- **A. 이익 규모 대비 상향:** 예상 EPS 증가분을 주가로 나눈 값(이익수익률 변화, %p). 정유·철강처럼 주가가 이익에 비해 싼 업종에서 크게 나온다.
- **B. 성장률 상향:** 90일 전 예상 대비 증가율. 90일 전에도 주당 $0.25 이상 흑자였던 회사만 본다.
- **주가 90일**은 같은 기간 정규장 종가 변화(Yahoo chart close: split-adjusted, not dividend-adjusted)다. **PER 변화**가 음수면 주가가 EPS 예상 증가를 덜 따라갔다는 뜻이며 저평가의 증거는 아니다. 기간 중 액면분할이 있으면 PER 변화를 산출하지 않는다.
- 7·30·60·90일 전 값은 Yahoo가 제공한 수치다(회계기준 미표시). 우리 원장(metric_log)의 과거 관측으로 쓰지 않는다. 과거 값의 대상 기간이 지금과 같은지는 제공자 자료로 확인할 수 없다.
- 추적 추천이나 매수 추천이 아니다. 후보를 좁히는 첫 단계다.

## 여러 회사가 동시에 상향되는 업종

같은 업종에서 3곳 이상이 동시에 후보에 오르면 업종 전체의 이익 환경이 바뀌는 중일 수 있다.

- **Semiconductors** 9곳: NVDA, SKHY, MRVL, MPWR, UMC, CBRS, SWKS, SMTC, LASR
- **Oil & Gas E&P** 9곳: COP, EOG, OXY, APA, CHRD, CRGY, TALO, REPX, FTW
- **Oil & Gas Midstream** 7곳: LNG, CQP, VG, FRO, CMBT, INSW, DHT
- **Software - Application** 6곳: MSTR, U, MNDY, SMWB, SPT, CRNC
- **Oil & Gas Integrated** 5곳: XOM, SHEL, TTE, BP, EQNR
- **Steel** 4곳: NUE, STLD, RS, CLF
- **Communication Equipment** 4곳: HPE, LITE, VIAV, HLIT
- **Banks - Regional** 4곳: FCNCA, HBT, BSVN, BWFG
- **Computer Hardware** 3곳: DELL, P, SMCI
- **Electronic Components** 3곳: FLEX, CLS, SANM
- **Electronics & Computer Distribution** 3곳: SNX, ARW, AVT
- **Oil & Gas Drilling** 3곳: PTEN, HP, NBR
- **Specialty Chemicals** 3곳: CLMT, ASPN, GEVO
- **Marine Shipping** 3곳: NMM, SB, SHIP

## A. 이익 규모 대비 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CVI|Oil & Gas Refining & Marketing|$3.2B|$2.19 → $8.02|+266%|+20.08%p|4/0|-40%|-84%|예|
|2|MSTR|Software - Application|$27.7B|$13.83 → $24.07|+74%|+15.91%p|3/2|-50%|-71%|-|
|3|CLF|Steel|$6.4B|$0.63 → $2.21|+251%|+14.15%p|1/0|-6%|-73%|예|
|4|DK|Oil & Gas Refining & Marketing|$3.4B|$4.49 → $11.54|+157%|+12.70%p|6/3|-26%|-71%|-|
|5|FTW|Oil & Gas E&P|$323M|$-0.59 → $0.54|적자→흑자|+10.99%p|3/0|-3%|미산출|-|
|6|REPX|Oil & Gas E&P|$852M|$7.89 → $11.94|+51%|+10.50%p|4/0|-11%|-41%|예|
|7|CRGY|Oil & Gas E&P|$5.2B|$2.18 → $3.05|+40%|+8.07%p|8/3|-26%|-47%|-|
|8|SMCI|Computer Hardware|$14.7B|$5.33 → $6.95|+30%|+7.25%p|17/0|-40%|-54%|예|
|9|SATL|Aerospace & Defense|$351M|$-0.03 → $0.12|적자→흑자|+6.75%p|3/0|-52%|미산출|예|
|10|AMC|Entertainment|$2.9B|$-0.12 → $0.09|적자→흑자|+6.54%p|1/0|+39%|미산출|예|
|11|VG|Oil & Gas Midstream|$28.8B|$1.00 → $1.69|+70%|+6.09%p|7/0|-26%|-57%|예|
|12|GPRE|Chemicals|$852M|$1.56 → $2.28|+46%|+5.93%p|2/1|-21%|-46%|-|
|13|FRO|Oil & Gas Midstream|$11.5B|$4.36 → $7.26|+66%|+5.62%p|2/1|+7%|-36%|예|
|14|AVT|Electronics & Computer Distribution|$6.2B|$10.40 → $14.65|+41%|+5.60%p|3/0|-18%|-42%|예|
|15|SKHY|Semiconductors|$900.9B|$33.80 → $40.44|+20%|+5.20%p|5/0|-32%|-43%|-|
|16|SHIP|Marine Shipping|$358M|$2.54 → $3.37|+32%|+5.00%p|1/0|-9%|-32%|-|
|17|DHT|Oil & Gas Midstream|$3.7B|$2.23 → $3.35|+50%|+4.85%p|6/0|+8%|-28%|예|
|18|NMM|Marine Shipping|$2.5B|$17.40 → $21.48|+24%|+4.62%p|1/0|-4%|-22%|예|
|19|BUR|Asset Management|$753M|$0.54 → $0.69|+28%|+4.41%p|1/0|-22%|-39%|-|
|20|BXDC|REIT - Specialty|$1.5B|$0.49 → $1.11|+126%|+4.09%p|2/0|-23%|-66%|-|

## B. 성장률 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CVI|Oil & Gas Refining & Marketing|$3.2B|$2.19 → $8.02|+266%|+20.08%p|4/0|-40%|-84%|예|
|2|CLF|Steel|$6.4B|$0.63 → $2.21|+251%|+14.15%p|1/0|-6%|-73%|예|
|3|GKOS|Medical Devices|$15.7B|$0.50 → $1.41|+179%|+0.34%p|13/0|+56%|-44%|예|
|4|DK|Oil & Gas Refining & Marketing|$3.4B|$4.49 → $11.54|+157%|+12.70%p|6/3|-26%|-71%|-|
|5|SPCX|Aerospace & Defense|$1835.1B|$1.82 → $4.34|+138%|+1.86%p|20/1|-9%|-62%|예|
|6|BXDC|REIT - Specialty|$1.5B|$0.49 → $1.11|+126%|+4.09%p|2/0|-23%|-66%|-|
|7|SEI|Oil & Gas Equipment & Services|$6.5B|$1.86 → $4.07|+119%|+3.41%p|5/2|+1%|-54%|-|
|8|CBRL|Restaurants|$1.6B|$1.68 → $2.99|+78%|+1.82%p|2/0|+46%|-18%|예|
|9|MSTR|Software - Application|$27.7B|$13.83 → $24.07|+74%|+15.91%p|3/2|-50%|-71%|-|
|10|MMED|Medical Instruments & Supplies|$5.5B|$0.65 → $1.12|+72%|+2.38%p|8/0|-13%|-49%|-|
|11|VG|Oil & Gas Midstream|$28.8B|$1.00 → $1.69|+70%|+6.09%p|7/0|-26%|-57%|예|
|12|FRO|Oil & Gas Midstream|$11.5B|$4.36 → $7.26|+66%|+5.62%p|2/1|+7%|-36%|예|
|13|CODI|Conglomerates|$1.0B|$0.55 → $0.90|+62%|+2.53%p|3/0|+25%|-23%|-|
|14|CMBT|Oil & Gas Midstream|$5.8B|$1.34 → $2.16|+62%|+4.09%p|2/0|+4%|-36%|예|
|15|PTEN|Oil & Gas Drilling|$4.0B|$0.29 → $0.47|+61%|+1.70%p|7/0|-18%|-49%|-|
|16|CHRD|Oil & Gas E&P|$6.7B|$14.15 → $21.77|+54%|+6.01%p|15/2|-16%|-46%|예|
|17|REPX|Oil & Gas E&P|$852M|$7.89 → $11.94|+51%|+10.50%p|4/0|-11%|-41%|예|
|18|U|Software - Application|$23.2B|$1.74 → $2.62|+51%|+1.69%p|15/0|+24%|-18%|-|
|19|CLMT|Specialty Chemicals|$2.6B|$2.19 → $3.28|+50%|+3.70%p|4/1|-48%|-65%|-|
|20|CBRS|Semiconductors|$23.4B|$1.27 → $1.86|+46%|+0.61%p|9/0|-50%|-66%|예|

전체 결과: `data/processed/revision_screen/20261209T114004Z_48293434055-1.json.gz`
