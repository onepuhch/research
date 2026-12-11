# 이익 예상치 상향 스크리너

최신 시도: 2026-12-11 23:50 KST · 상태 **정상** · 마지막 완전 정상 결과: 2026-12-11 23:50 KST

|단계|요청|정상|자료 부족|실패|미시도|
|---|---|---|---|---|---|
|상장 목록(SEC)|1|1|0|0|0|
|Yahoo 접속|1|1|0|0|0|
|시세 일괄 조회|7581|7581|0|0|0|
|EPS 예상치|3120|2372|748|0|0|
|업종(후보)|106|106|0|0|0|
|주가 비교(상위)|31|31|0|0|0|

증권사들이 **내년(다음 회계연도) EPS 예상치**를 최근 90일 동안 얼마나 올렸는지 본다. 내년에 흑자이고, 최근 30일에도 오르고, 올린 증권사가 내린 곳보다 많은 회사만 남긴다.

- **A. 이익 규모 대비 상향:** 예상 EPS 증가분을 주가로 나눈 값(이익수익률 변화, %p). 정유·철강처럼 주가가 이익에 비해 싼 업종에서 크게 나온다.
- **B. 성장률 상향:** 90일 전 예상 대비 증가율. 90일 전에도 주당 $0.25 이상 흑자였던 회사만 본다.
- **주가 90일**은 같은 기간 정규장 종가 변화(Yahoo chart close: split-adjusted, not dividend-adjusted)다. **PER 변화**가 음수면 주가가 EPS 예상 증가를 덜 따라갔다는 뜻이며 저평가의 증거는 아니다. 기간 중 액면분할이 있으면 PER 변화를 산출하지 않는다.
- 7·30·60·90일 전 값은 Yahoo가 제공한 수치다(회계기준 미표시). 우리 원장(metric_log)의 과거 관측으로 쓰지 않는다. 과거 값의 대상 기간이 지금과 같은지는 제공자 자료로 확인할 수 없다.
- 추적 추천이나 매수 추천이 아니다. 후보를 좁히는 첫 단계다.

## 여러 회사가 동시에 상향되는 업종

같은 업종에서 3곳 이상이 동시에 후보에 오르면 업종 전체의 이익 환경이 바뀌는 중일 수 있다.

- **Semiconductors** 7곳: MRVL, MPWR, UMC, CBRS, SWKS, SMTC, LASR
- **Oil & Gas E&P** 6곳: EOG, OXY, APA, CHRD, REPX, FTW
- **Software - Application** 6곳: MSTR, U, MNDY, SMWB, SPT, CRNC
- **Oil & Gas Integrated** 5곳: CVX, SHEL, TTE, BP, EQNR
- **Oil & Gas Midstream** 5곳: LNG, VG, FRO, CMBT, DHT
- **Steel** 4곳: NUE, STLD, RS, CLF
- **Communication Equipment** 4곳: HPE, LITE, VIAV, HLIT
- **Banks - Regional** 4곳: FCNCA, HBT, BSVN, BWFG
- **Electronics & Computer Distribution** 4곳: SNX, ARW, AVT, NSIT
- **Marine Shipping** 4곳: MATX, NMM, SB, SHIP
- **Computer Hardware** 3곳: DELL, P, SMCI
- **Electronic Components** 3곳: FLEX, CLS, SANM
- **Oil & Gas Drilling** 3곳: PTEN, HP, NBR
- **Specialty Chemicals** 3곳: CLMT, ASPN, GEVO
- **Semiconductor Equipment & Materials** 3곳: AXTI, COHU, UCTT

## A. 이익 규모 대비 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CVI|Oil & Gas Refining & Marketing|$3.1B|$2.87 → $8.02|+179%|+18.71%p|4/0|-42%|-79%|예|
|2|MSTR|Software - Application|$26.4B|$13.83 → $24.07|+74%|+16.60%p|3/2|-51%|-72%|-|
|3|CLF|Steel|$6.1B|$0.74 → $2.20|+198%|+13.64%p|1/0|-10%|-70%|예|
|4|REPX|Oil & Gas E&P|$778M|$7.89 → $11.94|+51%|+11.53%p|4/0|-13%|-42%|예|
|5|FTW|Oil & Gas E&P|$321M|$-0.59 → $0.54|적자→흑자|+11.09%p|3/0|-2%|미산출|-|
|6|SMCI|Computer Hardware|$14.4B|$5.33 → $6.95|+30%|+7.41%p|17/0|-44%|-57%|예|
|7|SATL|Aerospace & Defense|$368M|$-0.03 → $0.12|적자→흑자|+6.51%p|3/0|-48%|미산출|예|
|8|VG|Oil & Gas Midstream|$27.0B|$1.00 → $1.69|+70%|+6.48%p|7/0|-28%|-58%|예|
|9|FRO|Oil & Gas Midstream|$10.0B|$4.36 → $7.26|+66%|+6.46%p|2/1|-3%|-42%|예|
|10|CHRD|Oil & Gas E&P|$6.2B|$14.23 → $21.58|+52%|+6.32%p|15/2|-18%|-46%|-|
|11|AVT|Electronics & Computer Distribution|$6.1B|$10.40 → $14.65|+41%|+5.74%p|3/0|-26%|-47%|예|
|12|AMC|Entertainment|$3.3B|$-0.12 → $0.09|적자→흑자|+5.74%p|1/0|+54%|미산출|예|
|13|SHIP|Marine Shipping|$340M|$2.54 → $3.37|+32%|+5.33%p|1/0|-12%|-34%|-|
|14|DHT|Oil & Gas Midstream|$3.8B|$2.23 → $3.35|+50%|+5.25%p|6/0|+3%|-32%|예|
|15|GPRE|Chemicals|$851M|$1.68 → $2.30|+37%|+5.15%p|2/1|-18%|-40%|-|
|16|NMM|Marine Shipping|$2.5B|$17.40 → $21.48|+24%|+4.78%p|1/0|-6%|-24%|예|
|17|BUR|Asset Management|$743M|$0.54 → $0.69|+28%|+4.51%p|1/0|-22%|-39%|-|
|18|ASPN|Specialty Chemicals|$372M|$-0.18 → $0.02|적자→흑자|+4.37%p|1/0|-8%|미산출|예|
|19|BXDC|REIT - Specialty|$1.5B|$0.49 → $1.11|+126%|+4.10%p|2/0|-25%|-67%|-|
|20|CLMT|Specialty Chemicals|$2.4B|$2.19 → $3.28|+50%|+4.05%p|4/1|-50%|-66%|-|

## B. 성장률 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CLF|Steel|$6.1B|$0.74 → $2.20|+198%|+13.64%p|1/0|-10%|-70%|예|
|2|CVI|Oil & Gas Refining & Marketing|$3.1B|$2.87 → $8.02|+179%|+18.71%p|4/0|-42%|-79%|예|
|3|GKOS|Medical Devices|$15.2B|$0.50 → $1.41|+179%|+0.35%p|13/0|+52%|-45%|예|
|4|SPCX|Aerospace & Defense|$1873.1B|$1.82 → $4.33|+138%|+1.81%p|20/1|-8%|-61%|예|
|5|BXDC|REIT - Specialty|$1.5B|$0.49 → $1.11|+126%|+4.10%p|2/0|-25%|-67%|-|
|6|SEI|Oil & Gas Equipment & Services|$6.0B|$1.86 → $4.07|+119%|+3.67%p|5/2|-5%|-57%|-|
|7|CBRL|Restaurants|$1.5B|$1.68 → $2.99|+78%|+1.91%p|2/0|+39%|-22%|예|
|8|MSTR|Software - Application|$26.4B|$13.83 → $24.07|+74%|+16.60%p|3/2|-51%|-72%|-|
|9|MMED|Medical Instruments & Supplies|$5.4B|$0.65 → $1.10|+70%|+2.35%p|8/0|-14%|-49%|-|
|10|VG|Oil & Gas Midstream|$27.0B|$1.00 → $1.69|+70%|+6.48%p|7/0|-28%|-58%|예|
|11|FRO|Oil & Gas Midstream|$10.0B|$4.36 → $7.26|+66%|+6.46%p|2/1|-3%|-42%|예|
|12|CODI|Conglomerates|$1.0B|$0.55 → $0.90|+62%|+2.61%p|3/0|+21%|-26%|-|
|13|CMBT|Oil & Gas Midstream|$5.3B|$1.34 → $2.16|+62%|+4.51%p|2/0|-2%|-39%|예|
|14|PTEN|Oil & Gas Drilling|$3.5B|$0.29 → $0.47|+61%|+1.91%p|7/0|-20%|-50%|-|
|15|CHRD|Oil & Gas E&P|$6.2B|$14.23 → $21.58|+52%|+6.32%p|15/2|-18%|-46%|-|
|16|REPX|Oil & Gas E&P|$778M|$7.89 → $11.94|+51%|+11.53%p|4/0|-13%|-42%|예|
|17|U|Software - Application|$23.1B|$1.74 → $2.62|+51%|+1.69%p|15/0|+19%|-21%|-|
|18|CLMT|Specialty Chemicals|$2.4B|$2.19 → $3.28|+50%|+4.05%p|4/1|-50%|-66%|-|
|19|CBRS|Semiconductors|$24.8B|$1.27 → $1.87|+47%|+0.58%p|9/0|-48%|-64%|예|
|20|NBR|Oil & Gas Drilling|$1.1B|$3.61 → $5.24|+45%|+2.29%p|2/0|-16%|-42%|예|

전체 결과: `data/processed/revision_screen/20261211T145019Z_48806496541-1.json.gz`
