# 이익 예상치 상향 스크리너

최신 시도: 2026-12-16 04:39 KST · 상태 **정상** · 마지막 완전 정상 결과: 2026-12-16 04:39 KST

|단계|요청|정상|자료 부족|실패|미시도|
|---|---|---|---|---|---|
|상장 목록(SEC)|1|1|0|0|0|
|Yahoo 접속|1|1|0|0|0|
|시세 일괄 조회|7566|7566|0|0|0|
|EPS 예상치|3103|2374|729|0|0|
|업종(후보)|102|102|0|0|0|
|주가 비교(상위)|30|30|0|0|0|

증권사들이 **내년(다음 회계연도) EPS 예상치**를 최근 90일 동안 얼마나 올렸는지 본다. 내년에 흑자이고, 최근 30일에도 오르고, 올린 증권사가 내린 곳보다 많은 회사만 남긴다.

- **A. 이익 규모 대비 상향:** 예상 EPS 증가분을 주가로 나눈 값(이익수익률 변화, %p). 정유·철강처럼 주가가 이익에 비해 싼 업종에서 크게 나온다.
- **B. 성장률 상향:** 90일 전 예상 대비 증가율. 90일 전에도 주당 $0.25 이상 흑자였던 회사만 본다.
- **주가 90일**은 같은 기간 정규장 종가 변화(Yahoo chart close: split-adjusted, not dividend-adjusted)다. **PER 변화**가 음수면 주가가 EPS 예상 증가를 덜 따라갔다는 뜻이며 저평가의 증거는 아니다. 기간 중 액면분할이 있으면 PER 변화를 산출하지 않는다.
- 7·30·60·90일 전 값은 Yahoo가 제공한 수치다(회계기준 미표시). 우리 원장(metric_log)의 과거 관측으로 쓰지 않는다. 과거 값의 대상 기간이 지금과 같은지는 제공자 자료로 확인할 수 없다.
- 추적 추천이나 매수 추천이 아니다. 후보를 좁히는 첫 단계다.

## 여러 회사가 동시에 상향되는 업종

같은 업종에서 3곳 이상이 동시에 후보에 오르면 업종 전체의 이익 환경이 바뀌는 중일 수 있다.

- **Semiconductors** 7곳: MRVL, MPWR, UMC, CBRS, LSCC, SWKS, LASR
- **Oil & Gas Midstream** 6곳: LNG, VG, FRO, CMBT, DHT, TNK
- **Software - Application** 6곳: MSTR, U, MNDY, SMWB, SPT, CRNC
- **Oil & Gas Integrated** 4곳: SHEL, TTE, BP, EQNR
- **Steel** 4곳: NUE, STLD, RS, CLF
- **Banks - Regional** 4곳: FCNCA, HBT, BSVN, BWFG
- **Electronics & Computer Distribution** 4곳: SNX, ARW, AVT, NSIT
- **Oil & Gas E&P** 4곳: APA, CHRD, REPX, FTW
- **Marine Shipping** 4곳: MATX, NMM, SB, SHIP
- **Computer Hardware** 3곳: DELL, P, SMCI
- **Communication Equipment** 3곳: HPE, VIAV, HLIT
- **Electronic Components** 3곳: FLEX, CLS, SANM
- **Specialty Chemicals** 3곳: CLMT, ASPN, GEVO
- **Semiconductor Equipment & Materials** 3곳: AXTI, COHU, UCTT

## A. 이익 규모 대비 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CVI|Oil & Gas Refining & Marketing|$2.7B|$2.87 → $8.02|+179%|+20.89%p|4/0|-51%|-82%|예|
|2|MSTR|Software - Application|$25.1B|$13.14 → $24.07|+83%|+19.00%p|3/2|-53%|-74%|예|
|3|CLF|Steel|$5.8B|$0.74 → $2.20|+198%|+14.41%p|2/0|-16%|-72%|예|
|4|REPX|Oil & Gas E&P|$766M|$7.89 → $11.94|+51%|+11.67%p|4/0|-19%|-46%|예|
|5|FTW|Oil & Gas E&P|$321M|$-0.59 → $0.54|적자→흑자|+11.07%p|2/1|+1%|미산출|-|
|6|SMCI|Computer Hardware|$14.0B|$5.33 → $6.95|+30%|+7.63%p|17/0|-42%|-56%|예|
|7|SATL|Aerospace & Defense|$330M|$-0.03 → $0.12|적자→흑자|+7.21%p|3/0|-55%|미산출|예|
|8|FRO|Oil & Gas Midstream|$9.2B|$4.36 → $7.26|+66%|+7.02%p|2/1|-23%|-54%|예|
|9|VG|Oil & Gas Midstream|$25.4B|$1.00 → $1.69|+70%|+6.89%p|7/0|-28%|-58%|예|
|10|AVT|Electronics & Computer Distribution|$6.0B|$10.40 → $14.65|+41%|+5.85%p|3/0|-22%|-44%|예|
|11|CHRD|Oil & Gas E&P|$6.0B|$14.75 → $21.34|+45%|+5.81%p|15/1|-21%|-45%|-|
|12|DHT|Oil & Gas Midstream|$3.5B|$2.23 → $3.35|+50%|+5.69%p|6/0|-13%|-42%|예|
|13|SHIP|Marine Shipping|$320M|$2.54 → $3.37|+32%|+5.60%p|1/0|-18%|-38%|-|
|14|AMC|Entertainment|$3.4B|$-0.12 → $0.09|적자→흑자|+5.60%p|1/0|+41%|미산출|예|
|15|GPRE|Chemicals|$876M|$1.68 → $2.30|+37%|+4.97%p|2/1|-18%|-40%|-|
|16|BUR|Asset Management|$683M|$0.54 → $0.69|+28%|+4.88%p|1/0|-16%|-34%|-|
|17|NMM|Marine Shipping|$2.4B|$17.40 → $21.48|+24%|+4.83%p|1/0|-11%|-28%|예|
|18|ASPN|Specialty Chemicals|$393M|$-0.18 → $0.02|적자→흑자|+4.62%p|1/0|-13%|미산출|예|
|19|CLMT|Specialty Chemicals|$2.3B|$2.19 → $3.28|+50%|+4.25%p|3/2|-55%|-70%|-|
|20|BXDC|REIT - Specialty|$1.5B|$0.48 → $1.11|+131%|+4.22%p|2/0|-24%|-67%|예|

## B. 성장률 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CLF|Steel|$5.8B|$0.74 → $2.20|+198%|+14.41%p|2/0|-16%|-72%|예|
|2|GKOS|Medical Devices|$15.8B|$0.50 → $1.41|+179%|+0.34%p|13/0|+60%|-43%|예|
|3|CVI|Oil & Gas Refining & Marketing|$2.7B|$2.87 → $8.02|+179%|+20.89%p|4/0|-51%|-82%|예|
|4|BXDC|REIT - Specialty|$1.5B|$0.48 → $1.11|+131%|+4.22%p|2/0|-24%|-67%|예|
|5|SPCX|Aerospace & Defense|$2020.7B|$1.86 → $4.25|+128%|+1.61%p|6/0|-3%|-57%|-|
|6|SEI|Oil & Gas Equipment & Services|$6.1B|$1.86 → $4.07|+119%|+3.62%p|5/2|-7%|-58%|-|
|7|MSTR|Software - Application|$25.1B|$13.14 → $24.07|+83%|+19.00%p|3/2|-53%|-74%|예|
|8|CBRL|Restaurants|$1.4B|$1.68 → $2.99|+78%|+2.07%p|6/0|+54%|-14%|예|
|9|MMED|Medical Instruments & Supplies|$5.8B|$0.65 → $1.10|+70%|+2.21%p|8/0|-10%|-47%|-|
|10|VG|Oil & Gas Midstream|$25.4B|$1.00 → $1.69|+70%|+6.89%p|7/0|-28%|-58%|예|
|11|FRO|Oil & Gas Midstream|$9.2B|$4.36 → $7.26|+66%|+7.02%p|2/1|-23%|-54%|예|
|12|CODI|Conglomerates|$1.0B|$0.55 → $0.90|+62%|+2.56%p|3/0|+22%|-25%|-|
|13|CMBT|Oil & Gas Midstream|$5.1B|$1.34 → $2.16|+62%|+4.68%p|2/0|-11%|-45%|예|
|14|REPX|Oil & Gas E&P|$766M|$7.89 → $11.94|+51%|+11.67%p|4/0|-19%|-46%|예|
|15|U|Software - Application|$21.5B|$1.74 → $2.62|+51%|+1.82%p|15/0|+18%|-22%|-|
|16|CLMT|Specialty Chemicals|$2.3B|$2.19 → $3.28|+50%|+4.25%p|3/2|-55%|-70%|-|
|17|CBRS|Semiconductors|$26.9B|$1.27 → $1.87|+47%|+0.54%p|9/0|-46%|-64%|예|
|18|NBR|Oil & Gas Drilling|$1.0B|$3.61 → $5.24|+45%|+2.37%p|2/0|-18%|-44%|예|
|19|CHRD|Oil & Gas E&P|$6.0B|$14.75 → $21.34|+45%|+5.81%p|15/1|-21%|-45%|-|
|20|AVT|Electronics & Computer Distribution|$6.0B|$10.40 → $14.65|+41%|+5.85%p|3/0|-22%|-44%|예|

전체 결과: `data/processed/revision_screen/20261215T193914Z_49629526214-1.json.gz`
