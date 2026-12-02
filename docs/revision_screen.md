# 이익 예상치 상향 스크리너

최신 시도: 2026-12-03 06:42 KST · 상태 **정상** · 마지막 완전 정상 결과: 2026-12-03 06:42 KST

|단계|요청|정상|자료 부족|실패|미시도|
|---|---|---|---|---|---|
|상장 목록(SEC)|1|1|0|0|0|
|Yahoo 접속|1|1|0|0|0|
|시세 일괄 조회|7592|7592|0|0|0|
|EPS 예상치|3199|2409|790|0|0|
|업종(후보)|106|106|0|0|0|
|주가 비교(상위)|28|28|0|0|0|

증권사들이 **내년(다음 회계연도) EPS 예상치**를 최근 90일 동안 얼마나 올렸는지 본다. 내년에 흑자이고, 최근 30일에도 오르고, 올린 증권사가 내린 곳보다 많은 회사만 남긴다.

- **A. 이익 규모 대비 상향:** 예상 EPS 증가분을 주가로 나눈 값(이익수익률 변화, %p). 정유·철강처럼 주가가 이익에 비해 싼 업종에서 크게 나온다.
- **B. 성장률 상향:** 90일 전 예상 대비 증가율. 90일 전에도 주당 $0.25 이상 흑자였던 회사만 본다.
- **주가 90일**은 같은 기간 정규장 종가 변화(Yahoo chart close: split-adjusted, not dividend-adjusted)다. **PER 변화**가 음수면 주가가 EPS 예상 증가를 덜 따라갔다는 뜻이며 저평가의 증거는 아니다. 기간 중 액면분할이 있으면 PER 변화를 산출하지 않는다.
- 7·30·60·90일 전 값은 Yahoo가 제공한 수치다(회계기준 미표시). 우리 원장(metric_log)의 과거 관측으로 쓰지 않는다. 과거 값의 대상 기간이 지금과 같은지는 제공자 자료로 확인할 수 없다.
- 추적 추천이나 매수 추천이 아니다. 후보를 좁히는 첫 단계다.

## 여러 회사가 동시에 상향되는 업종

같은 업종에서 3곳 이상이 동시에 후보에 오르면 업종 전체의 이익 환경이 바뀌는 중일 수 있다.

- **Oil & Gas E&P** 11곳: COP, EOG, OXY, FANG, PR, OVV, APA, CHRD, CRGY, TALO, REPX
- **Semiconductors** 9곳: NVDA, SKHY, MRVL, MPWR, CBRS, SWKS, LSCC, SMTC, LASR
- **Oil & Gas Midstream** 8곳: LNG, VG, CQP, FRO, INSW, CMBT, STNG, DHT
- **Oil & Gas Integrated** 7곳: XOM, CVX, SHEL, TTE, BP, EQNR, CVE
- **Steel** 4곳: NUE, STLD, RS, CLF
- **Communication Equipment** 4곳: HPE, LITE, VIAV, HLIT
- **Software - Application** 4곳: MSTR, U, SMWB, SPT
- **Computer Hardware** 3곳: DELL, P, SMCI
- **Electronics & Computer Distribution** 3곳: SNX, ARW, NSIT
- **Marine Shipping** 3곳: MATX, NMM, SB
- **Engineering & Construction** 3곳: LGN, ECG, AMRC
- **Oil & Gas Drilling** 3곳: PTEN, HP, NBR
- **Specialty Chemicals** 3곳: CLMT, GEVO, ASPN
- **Banks - Regional** 3곳: HBT, BSVN, BWFG

## A. 이익 규모 대비 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CVI|Oil & Gas Refining & Marketing|$3.5B|$2.19 → $8.02|+266%|+18.26%p|5/0|-27%|-80%|예|
|2|DK|Oil & Gas Refining & Marketing|$3.4B|$4.49 → $11.54|+157%|+12.60%p|7/1|-22%|-70%|-|
|3|CLF|Steel|$6.9B|$0.63 → $2.03|+222%|+11.55%p|5/0|+2%|-68%|예|
|4|MSTR|Software - Application|$35.7B|$15.79 → $24.07|+52%|+9.86%p|3/2|-41%|-61%|-|
|5|REPX|Oil & Gas E&P|$933M|$7.89 → $11.94|+51%|+9.60%p|4/0|-1%|-35%|예|
|6|CRGY|Oil & Gas E&P|$5.5B|$2.18 → $3.04|+40%|+7.67%p|12/0|-20%|-43%|-|
|7|AMC|Entertainment|$2.7B|$-0.12 → $0.09|적자→흑자|+7.21%p|2/0|+19%|미산출|예|
|8|DHT|Oil & Gas Midstream|$3.6B|$1.88 → $3.35|+78%|+6.51%p|3/0|+10%|-38%|예|
|9|SMCI|Computer Hardware|$16.9B|$5.33 → $6.95|+30%|+6.33%p|12/0|-32%|-48%|예|
|10|GPRE|Chemicals|$831M|$1.56 → $2.28|+46%|+6.08%p|2/1|-26%|-49%|-|
|11|FRO|Oil & Gas Midstream|$10.9B|$4.36 → $7.26|+66%|+5.94%p|4/1|+9%|-35%|예|
|12|CHRD|Oil & Gas E&P|$6.9B|$14.15 → $21.83|+54%|+5.88%p|15/1|-9%|-41%|예|
|13|SATL|Aerospace & Defense|$422M|$-0.03 → $0.12|적자→흑자|+5.62%p|3/0|-40%|미산출|예|
|14|VG|Oil & Gas Midstream|$32.8B|$1.00 → $1.69|+70%|+5.33%p|3/1|-11%|-48%|예|
|15|SKHY|Semiconductors|$926.5B|$33.80 → $40.44|+20%|+5.06%p|3/0|-18%|-32%|-|
|16|NMM|Marine Shipping|$2.5B|$17.40 → $21.48|+24%|+4.78%p|1/0|-7%|-24%|예|
|17|BUR|Asset Management|$817M|$0.54 → $0.69|+28%|+4.07%p|1/0|-12%|-31%|-|
|18|BXDC|REIT - Specialty|$1.6B|$0.49 → $1.11|+126%|+3.97%p|2/0|-23%|-66%|-|
|19|EQNR|Oil & Gas Integrated|$96.3B|$3.66 → $5.27|+44%|+3.94%p|5/1|-6%|-34%|예|
|20|CVE|Oil & Gas Integrated|$51.8B|$2.51 → $3.54|+41%|+3.60%p|3/0|-13%|-39%|예|

## B. 성장률 상향

|순위|종목|업종|시가총액|내년 EPS 예상 (90일 전 → 지금)|변화|이익수익률 변화|30일 상향/하향|주가 90일|PER 변화|꾸준히 상향|
|---|---|---|---|---|---|---|---|---|---|---|
|1|CVI|Oil & Gas Refining & Marketing|$3.5B|$2.19 → $8.02|+266%|+18.26%p|5/0|-27%|-80%|예|
|2|CLF|Steel|$6.9B|$0.63 → $2.03|+222%|+11.55%p|5/0|+2%|-68%|예|
|3|GKOS|Medical Devices|$15.7B|$0.50 → $1.41|+179%|+0.34%p|10/0|+47%|-47%|예|
|4|DK|Oil & Gas Refining & Marketing|$3.4B|$4.49 → $11.54|+157%|+12.60%p|7/1|-22%|-70%|-|
|5|SPCX|Aerospace & Defense|$1899.6B|$1.78 → $4.23|+138%|+1.75%p|14/1|-8%|-61%|예|
|6|BXDC|REIT - Specialty|$1.6B|$0.49 → $1.11|+126%|+3.97%p|2/0|-23%|-66%|-|
|7|DHT|Oil & Gas Midstream|$3.6B|$1.88 → $3.35|+78%|+6.51%p|3/0|+10%|-38%|예|
|8|VG|Oil & Gas Midstream|$32.8B|$1.00 → $1.69|+70%|+5.33%p|3/1|-11%|-48%|예|
|9|FRO|Oil & Gas Midstream|$10.9B|$4.36 → $7.26|+66%|+5.94%p|4/1|+9%|-35%|예|
|10|CODI|Conglomerates|$1.1B|$0.55 → $0.90|+62%|+2.32%p|4/1|+27%|-22%|-|
|11|CHRD|Oil & Gas E&P|$6.9B|$14.15 → $21.83|+54%|+5.88%p|15/1|-9%|-41%|예|
|12|U|Software - Application|$23.5B|$1.72 → $2.65|+54%|+1.75%p|9/0|+27%|-17%|예|
|13|PTEN|Oil & Gas Drilling|$4.3B|$0.31 → $0.48|+52%|+1.46%p|6/0|-11%|-42%|-|
|14|MSTR|Software - Application|$35.7B|$15.79 → $24.07|+52%|+9.86%p|3/2|-41%|-61%|-|
|15|REPX|Oil & Gas E&P|$933M|$7.89 → $11.94|+51%|+9.60%p|4/0|-1%|-35%|예|
|16|CLMT|Specialty Chemicals|$2.8B|$2.19 → $3.28|+50%|+3.51%p|2/1|-46%|-64%|-|
|17|CBRS|Semiconductors|$29.7B|$1.27 → $1.86|+46%|+0.48%p|1/0|-39%|-58%|예|
|18|GPRE|Chemicals|$831M|$1.56 → $2.28|+46%|+6.08%p|2/1|-26%|-49%|-|
|19|NBR|Oil & Gas Drilling|$1.2B|$3.61 → $5.24|+45%|+2.00%p|2/0|-12%|-40%|예|
|20|EQNR|Oil & Gas Integrated|$96.3B|$3.66 → $5.27|+44%|+3.94%p|5/1|-6%|-34%|예|

전체 결과: `data/processed/revision_screen/20261202T214220Z_46976966696-1.json.gz`
