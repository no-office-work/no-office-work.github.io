# 쿠팡·스마트스토어 정산 누락·차액 찾기 · 셀러 마진 계산기 — 노오피스 워크

쿠팡과 스마트스토어를 같이 파는 셀러의 **정산서에서 안 들어온 돈을 찾는 일**을 합니다. 이번 달 주문 내역과 판매자센터 정산서를 주문번호로 맞춰, 입금이 없는 주문과 금액이 다른 줄만 뽑아 드립니다(49,000원·3영업일·채널 2곳). 파일 **앞 10줄은 무료로 먼저 대조**해 드립니다. 원본은 복사본만 받고, 결과를 발송한 뒤 7일 이내에 파기합니다.

**[사이트 바로가기 → no-office-work.github.io](https://no-office-work.github.io/)**

아래 무료 도구는 **회원가입 없이, 올린 파일이 서버로 전송되지 않고** 브라우저 안에서만 계산됩니다.

**결제 전에 결과를 먼저 보세요.** 정산서와 주문 내역의 앞 10줄을 보내주시면 영업일 하루 안에 결과 1쪽을 보내드립니다(무료·1인 1회). 전체 대조는 크몽에서 결제하실 수 있습니다 — https://kmong.com/gig/905853

---

## 바로 눌러서 쓰는 무료 도구

**① 주문·정산 대조 체험기 — 내 파일로 직접 돌려보기 (4탭)**
쿠팡 주문 상세와 정산서를 올리면 미정산·차액·수수료 과다 줄만, 정산 CSV를 올리면 채널별 미정산·차액 의심 건만, CS 문의는 8유형으로 분류해 답변 초안까지, 예약 대장은 오늘~모레 보낼 안내 대상과 문자 문구까지 뽑습니다. 결과는 CSV로 내려받습니다.
https://no-office-work.github.io/try.html

- 주문·정산 대조(채널 여러 곳 합치기) — https://no-office-work.github.io/try.html#orders
- CS·리뷰 8유형 분류 — https://no-office-work.github.io/try.html#cs
- 쿠팡 정산 대조(주정산 70%·최종 30%) — https://no-office-work.github.io/try.html#coupang

**② 스마트스토어 마진 계산기 — 건당 순이익·실수령액·손익분기 광고비**
판매가·원가·배송비·포장비·광고비·마켓 수수료·부가세를 넣으면 건당 순이익, 실제 마진율, 마켓 정산 실수령액, 손익분기 ROAS, 월 목표 판매량이 바로 나옵니다. 입력값은 저장하지 않습니다.
https://no-office-work.github.io/margin.html

**③ 무료 양식 3종 — 견적서·거래명세서·발주서 (엑셀, 매크로 없음)**
품목·수량·단가만 적으면 공급가액·부가세·합계가 계산되고, 문서번호(날짜+이력)·유효기간·납기 D-day가 자동으로 붙습니다. A4 세로 1장 인쇄 설정, 품목 20행, 엑셀 2016 이상·구글시트. 우리 회사 양식 그대로 수식만 넣는 세팅은 29,000원부터.
- 안내: https://no-office-work.github.io/forms.html
- 견적서: https://no-office-work.github.io/templates/quotation-template.xlsx
- 거래명세서: https://no-office-work.github.io/templates/statement-template.xlsx
- 발주서: https://no-office-work.github.io/templates/purchase-order-template.xlsx

**④ 무료 진단 — 내 파일 1개로 결과물 1장**
주문·정산 또는 문의·리뷰 CSV 1개와 한 줄 상황을 보내면 영업일 2일 안에 1쪽 진단 리포트를 만들어 보냅니다. 1인 1회·하루 3건, 계정·비밀번호·주민번호·카드번호는 받지 않고 결과를 발송한 뒤 7일 이내에 지웁니다. 수취인명·전화번호·주소 세 열만 지우면 됩니다.
https://no-office-work.github.io/diagnose.html

**⑤ 월말 주문·정산 5분 체크리스트**
중복 주문, 취소·반품 분리, 배송비 누락, 정산 차액 대조까지 — 정산 정리 전에 놓치기 쉬운 6가지 점검표입니다. 인쇄용으로도 쓰실 수 있습니다.
https://no-office-work.github.io/checklist.html

**⑥ 도입 판단 계산기 — 구축비가 몇 달이면 본전인지**
반복 업무에 쓰는 시간을 넣으면 월·연 절감 시간과 구축비 회수 개월을 계산합니다. 3개월 안에 회수되지 않으면 1단계만 권합니다.
https://no-office-work.github.io/roi.html

**⑦ 샘플 엑셀 2종 (가상 데이터로 채워 둠)**

- 정산 대조 3시트(가상 주문 20건·14컬럼, 수식은 200행까지 미리 채움) — https://no-office-work.github.io/templates/settlement-sample.xlsx
- 예약·안내·일일보고 취합 4시트(사용안내·예약문의 로그·안내대상 자동추출·일일마감 보고, 가상 24건) — https://no-office-work.github.io/templates/office-sample.xlsx
- 실행 환경: 1·2단계의 바탕화면 실행 아이콜·엑셀 버튼은 **Windows 기준**입니다(맥은 터미널 실행으로 따로 안내, 구글시트 메뉴 방식은 무관). 읽는 파일은 **엑셀(.xlsx)·CSV**이고 한글(.hwp)·PDF는 읽지 않습니다. CSV는 UTF-8 기준이며 CP949(EUC-KR)로 받아 글이 깨지면 엑셀에서 ‘CSV UTF-8’로 다시 저장하면 됩니다.
- 견적서·거래명세서·발주서 3종(빈 양식, 수식만) — 위 ③ 참고
- 구매대행 원가 시트(관부가세 계산기의 무료 샘플) — https://no-office-work.github.io/templates/purchasing-agent-cost-sample.xlsx

**⑧ 관부가세 계산기 — 관세·부가세 넣은 원가와 마진**
현지 상품가·국제배송비·관세율·판매가·플랫폼 수수료를 넣으면 관부가세, 총 매입원가, 건당 순수익, 마진율, 본전 판매가를 브라우저에서 계산합니다. 목록통관 150달러(미국 200달러) 기준 자동 판정, 관세율 프리셋과 직접 수정. 회원가입 없고 입력값은 저장·전송하지 않습니다.
https://no-office-work.github.io/customs.html

**⑨ 간이→일반 과세유형 전환 계산기 — 2027년 7월 전환 판정·부가세·재고매입세액**
2026년 공급대가를 넣으면 2027년 7월 1일 일반과세 전환 여부를 판정하고, 2027-01-25·2027-07-26·2028-01-25 세 번의 신고 세액과 재고매입세액, 손익분기 매입률을 계산합니다. 회원가입 없고 입력값은 저장·전송하지 않습니다.
https://no-office-work.github.io/vat-type.html

**⑩ English — Landed Cost & De Minimis Calculator (US · EU · UK · Korea)**
영문 무료 계산기입니다. 상품가·운임·관세율을 넣으면 미국(Section 301·FY2027 MPF/HMF)·EU(€3/품목·€2 UHF·IOSS VAT)·영국(£135)·한국($150/$200) 규정으로 관세·수입 부가세·landed cost·가격 하한을 계산합니다. 회원가입 없고 입력값은 저장·전송하지 않습니다.
https://no-office-work.github.io/landed-cost.html

**⑪ 웹 데이터 수집 — 공개 페이지 → 구글시트 자동 수집**
공개된 쇼핑몰 목록·게시판·공공 공고를 정해진 시각에 구글시트로 쌓고 바뀐 값만 알려 드리는 수집을 안내합니다. 결제 전 실제 10~20행 무료 샘플 먼저. 직접 만드는 파이썬 스타터 키트 49,000원, 맞춤 구축 49,000원부터. 로그인·캡차·약관·robots.txt가 막은 사이트(쿠팡·네이버쇼핑 등)는 수집하지 않습니다.
https://no-office-work.github.io/webdata.html

**⑫ 노코드 구글시트 템플릿 — 앱스 스크립트 코드 붙여넣기**
파이썬·서버 설치 없이 구글시트에서 확장 프로그램 → Apps Script → 코드 1개 붙여넣기 → 최초 1회 권한 승인으로 동작합니다. 1-A 키워드 새 글 알림 시트 29,000원 · 1-B 환율·시장지표 일일 기록 시트 19,000원 · 2종 세트 39,000원(단품 합 48,000원에서 9,000원 할인). 개인 Gmail 계정 권장. 리틀리·크티에서 판매합니다.
https://no-office-work.github.io/sheets.html

## 택배비 청구서, 스스로 점검하는 무료 가이드 4편

택배비·물류 진단 상품은 운영하지 않습니다. 청구서 구조를 이해하고 직접 점검하실 수 있게 정리한 무료 글만 남겨 두었습니다.

- 택배 청구서에서 먼저 볼 3가지 — 규격 구간·복수물품 할인·도서산간
  https://no-office-work.github.io/guides/parcel-invoice-check.html
- 추가운임 점검 — 부피무게(체적중량)·품목 할증·도서산간 청구서 검증법
  https://no-office-work.github.io/guides/parcel-surcharge-audit.html
- 반품·교환 왕복 택배비, 어디서 새는지 점검하는 방법(월 1회 30분)
  https://no-office-work.github.io/guides/parcel-return-loss.html
- 택배 단가 재계약 전 정리할 5가지 지표 — 월 출고 500~3,000건 셀러
  https://no-office-work.github.io/guides/parcel-rate-negotiation.html

## English — ecommerce payout reconciler for Etsy & Shopify

Two workbooks for sellers whose dashboard and bank never quite agree: match every order to the payout it produced, stamp one of seven codes (MATCHED · FEE DIFF · UNPAID · DUPLICATE · REFUND · ROUNDING · EXCLUDED), and see what each product actually keeps after fees, ads and returns. Excel 2016+ / Google Sheets / LibreOffice, no macros, nothing uploaded, no account.

- **Try the reconciler free in the browser** (samples are fictional) — https://no-office-work.github.io/en.html
- Payout Reconciler $19 · True Profit Calculator $9 · both $24 — single .xlsx + PDF quick start, one business, kept forever
- Free guides: payout reconciliation checklist — https://no-office-work.github.io/guides/en/payout-reconciliation-checklist.html
- Free guide: true margin & break-even ROAS — https://no-office-work.github.io/guides/en/true-margin-roas-guide.html
- Free guide: Etsy deposits vs Shopify payouts — matching orders to cash — https://no-office-work.github.io/guides/en/etsy-shopify-payout-reconciliation.html
- Free guide: chargeback rate 2026 — Visa VAMP, Mastercard ECM and the dispute file — https://no-office-work.github.io/guides/en/chargeback-rate-dispute-playbook.html
- Free guide: landed cost in 2026 — duty, import VAT and de minimis (US · EU · UK · Korea) — https://no-office-work.github.io/guides/en/landed-cost-duty-de-minimis-2026.html
- Free guide: cash conversion cycle for marketplace sellers — payout lag, inventory and cash — https://no-office-work.github.io/guides/en/seller-cash-conversion-cycle.html

## 실전 가이드 57편 (무료)

전체 목록: https://no-office-work.github.io/guides/ (57편)

**정산·마진**

- 온라인 셀러 통신판매업 신고·면제 기준·변경·폐업 신고 총정리 — 정부24 신청·구매안전서비스 이용확인증·등록면허세까지 (전자상거래법 §12·시행령 §13·§16·§17, 공정위 고시 제2022-4호 — 직전연도 통신판매 거래횟수 50회 미만(청약철회 제외) 또는 부가가치세법상 간이과세자, 현행 고시에 금액 기준 없음·간이과세 기준 1억 400만 원(2024-07-01 상향, 그 전 8,000만 원), 정부24 신고 수수료 없음·처리기간 3일, 선지급식 통신판매의 구매안전서비스 이용확인증·결제대금예치 이용 확인증·소명자료, 신고번호·사업자정보 표시와 공정위 공개페이지 연결, 변경신고 15일 이내, 휴업·폐업·영업재개 5일 전, 등록면허세 제3종 제89호 40,500원·22,500원·12,000원, 미신고 3,000만 원 이하 벌금·과태료 1차 200만 원, 스마트스토어·쿠팡 신고번호 기준, 가상 검산 68−11=57회·40,500×2=81,000원) — https://no-office-work.github.io/guides/seller-mail-order-business-registration.html
- 단순경비율 기준경비율 차이 — 직전연도 매출 6,000만·3,600만·2,400만 원, 주요경비 3종(매입원가·임차료·급여) 증빙과 재고 차감, 배율 상한 2.8배·3.4배, 전자상거래업 525101 86.0%/11.4% 가상 검산 640,200원·3,540,900원·1,481,700원·891,000원, 2027-05-31 신고기한, 무기장가산세 20%·기장세액공제 100만 원 — https://no-office-work.github.io/guides/expense-rate-simple-vs-standard.html
- 공동사업자(부부·동업) 세무 — 1거주자 소득금액 계산·손익분배비율 분배·각자 종합소득세, 부가세 연대납세(국세기본법 §25①), 특수관계인 합산과세(소득세법 §43③), 출자공동사업자 배당소득, 변동신고 기한 2026-01-02 시행(과세기간 종료일부터 15일·예 2027-01-15), 1억 원 50:50 세액 차이 708만 원·778.8만 원 검산 — https://no-office-work.github.io/guides/joint-business-partner-tax.html
- 수입세금계산서와 해외 인보이스 — 부가세 공제는 세관장 발급 수입세금계산서(공급가액=부가세 과세표준)·해외 인보이스는 종소세 필요경비, 수입 부가세 (과세가격 CIF+관세)×10%=119,340원, UNI-PASS 경로, 수입신고 수리일 속 과세기간 공제, 명의·§39 불공제, 수정수입세금계산서, 목록통관 150/200달러 자가사용 기준·사업자 통관고유부호, 가상 검산 134,340원·1,343,400원 — https://no-office-work.github.io/guides/import-tax-invoice-vat-proof.html
- 부가세 납부기한 연장·분납·카드 납부 수수료 — 부가세엔 분납 규정이 없어 국세징수법 §13 기한 연장·§14 납부고지 유예 승인 안에서 분납(사유 4가지·최대 9개월·특별재난지역 등 2년·6개월 초과 균등분납·기한 만료 3일 전 2027-01-22·10일 전 2027-01-15 승인 간주), 홈택스 신고분·고지분 경로, 예정고지 50%·50만 원 미만 미징수, 직권연장 공고 제2026-2호(2개월·2026-03-26), 납부지연가산세 일 0.022%·3%·월 0.67%·150만 원, 카드로택스 2026-05-22 종료 → 인터넷지로, 수수료 일반 0.7%/0.4%·간이과세자 부가세 0.4%/0.15%·연 1천억 원 이상 0.8%/0.5%(고시 제2026-1호), 가상 300만 원 검산 21,000·12,000·4,500·20,460원 — https://no-office-work.github.io/guides/seller-vat-payment-extension-card-fee.html
- 해외 판매 부가세 영세율·수출실적명세서 — 재화의 수출 §21 영세율과 §56② 첨부서류 미첨부 시 신고 불인정·영세율 과세표준 0.5% 가산세(§47조의2②2호·§47조의3②2호), 직수출·구매대행·수출대행·위탁판매 경계, 선적일 공급시기·소포수령증 발급일, 선적일 기준환율 환산(§59), 정산금 아닌 판매대금 전액 과세표준(§29③)·현지 부가세 제외, 플랫폼 수수료·FBA 비용은 부가세 공제 0·종소세 경비·대리납부 §52①, 수출실적명세서(별지 제40호)·영세율 매출명세서(별지 제29호)·소포수령증, 목록통관 영세율 간편적용(공지 202501082591), 간이수출신고 FOB 500만 원·목록통관 200만 원(고시 제2025-73호), 잠정가격 90일, 가상 검산 13,500,000원·환급 1,100,000원·가산세 16,875원 — https://no-office-work.github.io/guides/overseas-sale-zero-rate-export-statement.html
- 노란우산공제 소득공제 — 조세특례제한법 §86조의3, 2025년 납입분부터 사업소득금액 4천만 이하 600만·4천~6천 500만·6천~1억 400만·1억 초과 200만 원, 법인 대표 총급여 8천만 원 이하 근로소득금액, 부동산임대업 제외 비율(5,000만·임대 30% → 350만), 2026-07-01 개편 월 5만~150만·연 1,800만(추가납·1년치 선납), 압류·양도·담보 금지(§119)·공제금수급계좌, 공제사유 8가지(시행령 §37)·퇴직소득세(근속연수·환산급여, 3,500만·10년 352,000원), 중도해지 기타소득세 16.5%·300만 원 초과 종합합산·해약환급금 지급기준표, 120개월 이상 경영악화(20%↓)·해외이주 등 퇴직소득 예외, 가상 검산(절세 495,000~1,320,000원, 36개월 중도해지 실수령 7,515,000~17,010,000원) — https://no-office-work.github.io/guides/yellow-umbrella-deduction-seller.html
- 직장인 투잡 연말정산 vs 5월 종합소득세 — 소득세법 §137① 연말정산은 근로소득만·§70 5월 1~31일 합산신고(2026년 귀속 2027-05-31), 3.3%=소득세 3%+지방소득세 0.3%·기납부세액 차감(§76③4), 무신고 20%·부과 10%·납부지연 일 0.022%(국세기본법 §47조의2~4), 분할납부 §77(1천만 원 초과 2개월), 보수외소득 2,000만 원 초과 건보료 7.19%·장기요양 0.9994%(2027년)·11월분 반영(시행령 §41③), 연말정산 사업소득 특례 §144조의2(보험설계사·방문판매원), 가상 검산 49만 5,000원·99만 원·230만 1,750원 — https://no-office-work.github.io/guides/side-job-income-tax-year-end-vs-global.html
- 수입 셀러 KC 인증 대상·면제 — 전안법 §2·§10·§19·§26·§35(구매대행 특례)·§36(고지), 시행규칙 별표 13(2026-04-01), 어린이제품법 §2(만 13세 이하)·§30(구매대행 금지)·§41·§43, 수입식품법 §14·§15·§20·§42(인터넷 구매대행업 등록·수입신고, 5년 이하·5천만 원 이하), 위생용품법 §3·§8·§32, 관세법 §246조의3 안전성 검사·§237 통관 보류, 전파법 §58조의2 적합성평가, 가상 검산 개당 3,600원 — https://no-office-work.github.io/guides/kc-certification-purchasing-agency-exemption.html
- 온라인 셀러 사업용 계좌·신용카드 홈택스 등록 방법과 미신고 가산세(0.2%)·부가세/종소세 차이 총정리 (소득세법 §160조의5·§81조의8 사업용계좌 신고 기한 과세기간 개시일부터 6개월·2027년분 2027-06-30, 사용 대상 거래·인건비·임차료, 미신고 가산세는 수입금액×미신고일수/365(윤년 366)×0.2%와 대상 거래금액×0.2% 중 큰 금액·미사용은 미사용 금액×0.2%, 산출세액 없어도 적용, 가상 365,000,000원·72일 144,000원 vs 480,000원·미사용 14,000원, 사업용 신용카드 본인 명의 최대 50개·등록한 달의 다음 달 15일 이후 조회·등록 전 사용분과 미등록 카드는 수령명세서 '그 밖의 신용카드'로 공제·2026년 1월 등록 이력 없으면 사업용 신용카드 칸 기재 불가, 복식부기 기준 3억·1억 5천만·7,500만 원, 부가세/종소세 차이, 가상 2026년 2기 카드 매입세액 1,100,000원 검산) — https://no-office-work.github.io/guides/seller-business-account-card-registration.html
- 온라인 셀러 부가세 매입세액 불공제 사례 8가지 — 개인카드·접대비·업무용 차량·간이과세자 매입·세금계산서 지연수취/미등록 총정리 (부가가치세법 §39① 불공제 8가지 — 세금계산서 미수취·합계표 미제출, 사업 무관 지출·개인카드 가사지출, 비영업용 승용차, 기업업무추진비(접대비), 면세사업 관련·공통매입세액 안분(5%·500만 원·5만 원), 토지 관련, 사업자등록 전 매입 20일, 세금계산서 지연수취 0.5% 가산세·기한 후 1년 내 수정신고, 간이과세자 공급대가 0.5%·환급 없음, 불공제 매입세액 종합소득세 필요경비 인정 여부, 가상 2026년 2기 매입 12건 검산) — https://no-office-work.github.io/guides/seller-vat-non-deductible-expenses.html
- 온라인 셀러 부가세 조기환급·예정고지·일반환급 실무 — 초기 재고·설비 매입 시 환급받는 법과 50만 원 기준 (2026년 2기: 일반환급 확정신고기한 2027-01-25 후 30일=2027-02-24, 조기환급 15일=2027-02-09, 10월분 조기환급 2026-12-10, 조기환급 대상은 영세율·사업설비(감가상각자산)·재무구조개선 3가지로 상품 재고 제외, 예정고지는 직전 납부세액 50%가 50만 원 미만이면 고지서 없음·경계 100만 원, 사업부진 1/3 미달·조기환급이면 예정신고 전환, 간이과세자 환급 0, 환급가산금 연 3.1%) — https://no-office-work.github.io/guides/seller-vat-early-refund.html
- 온라인 셀러 부가세 수정신고·기한후신고·가산세 계산 총정리 — 무신고 20%·과소신고 10%·감면 50~90% 기준 (2026년 2기 기한 2027-01-25, 누락 매출 5,500,000원·추가 납부세액 500,000원 기준 과소신고가산세 10%=50,000원→1개월 이내 수정신고 90% 감면 5,000원, 무신고가산세 20%=100,000원→기한 후 신고 1주일 이내 75%(2027년 개정)·1개월 이내 50% 감면, 3개월 70,000원·6개월 80,000원·6개월 초과 100,000원, 납부지연가산세 1일 0.022%=하루 110원에 감면 없음·2027년부터 납부일까지 포함, 부정행위 40%, 간이과세자 4,800만원 미만 무신고가산세 0, 예정신고 50% 감면, 감면 제외(조사 착수·과세자료 해명 통지), 경계일 2/1·2/25·4/26·7/26, 홈택스 순서) — https://no-office-work.github.io/guides/seller-vat-amended-late-penalty.html
- 스마트스토어·쿠팡 현금영수증·세금계산서 발행 기준 총정리 — 셀러 직접 발행 여부·결제수단별 대행·이중발행 막는 법 (12월 매출 3,520,000원·부가세 320,000원 중 셀러가 직접 발행할 건은 자사몰 계좌이체 440,000원 한 건, 카드·간편결제는 카드사·PG가 전표를 발급하면 부가세법 §33②로 세금계산서 발급 금지(소매업도 요구 시 발급이지만 카드분은 불가), 스마트스토어는 Npay가 판매자 명의로 현금영수증 대행(국세청고시 제2025-20호 §4②)·세금계산서 미제공·현금성 결제는 신청 여부와 무관하게 국세청 전송, 수수료 계산서는 Npay→셀러 방향, 쿠팡은 카드전표·현금영수증으로 갈음하고 §33로 세금계산서 미발행·거래명세서는 별개, 포인트는 ‘기타’ 매출, 직거래 계좌이체는 전자상거래 소매업 현금영수증 의무발행(10만원·5일·20%=440,000원이면 88,000원), 4,800만원 미만 간이과세자 발급 불가·1억 400만원 일반 전환, 카드 2,200,000원에 세금계산서를 이중 발급하면 과세표준 5,200,000원·매출세액 520,000원(과다 200,000원)+가산세 40,000원(§60③5호 2%), §46① 1.3% 공제 28,600원 흔들림, 신고서 3줄 대조) — https://no-office-work.github.io/guides/seller-cash-receipt-tax-invoice.html
- 온라인 셀러 광고비·택배비·포장재 부가세 매입세액 공제 — 네이버·쿠팡·메타 광고와 택배비 증빙 (12월 지출 1,265,000원의 부가세 115,000원 → 일반과세자 105,000원·간이과세자 4,950원·차이 100,050원, 부가세법 §38·§39·§46·§63·시행령 §88·§73, 네이버는 충전이 아니라 유상 소진액 기준·매월 영업일 3일차·비즈머니 충전 카드전표 신고 불가(과다 15,455원), 쿠팡 광고는 정산금 자동 차감·익월 영업일 7일 이내 계산서·발행 3일 후 차감, 로켓그로스 물류비는 쿠팡풀필먼트서비스 발행·VAT 별도, 메타는 간편사업자등록 외국법인이라 계산서 없음·국세청 사전-2019-법령해석부가-0404로 공제 0원·VAT ID 넣으면 부가세 미부과, 택배는 계약 계산서 vs 일반과세자 소매점 카드전표 vs 4,800만원 미만 간이과세자 대리점 0원, 포장재 소매 카드전표·사업용 카드 등록 50개·다음 달부터 조회, 신고 전 3분 점검) — https://no-office-work.github.io/guides/seller-ad-shipping-vat-deduction.html

- 정산 엑셀 깨짐·비밀번호·날짜 오류 5가지 해결법 — 1월 부가세 신고 전 바로 여는 법 (스마트스토어 주문 엑셀 암호 4~16자·1만 건·해제법·푼 사본 주의, 정산내역은 암호 없음, CSV 한글 깨짐 UTF-8 BOM·텍스트/CSV에서 65001·949, 16자리 주문번호 4.12E+15와 15자리 정밀도·VLOOKUP 오염, 텍스트 숫자 SUM 누락 184,500원 검산, 2026.12.18 vs 2026-12-18 날짜 정렬, 병합 셀·상단 요약 행, 신고 전 3분 점검) — https://no-office-work.github.io/guides/seller-settlement-excel-errors.html
- 12월 주문·1월 정산 부가세 귀속시기 총정리 — 스마트스토어·쿠팡·배달앱 1월 25일 신고 기준 (12월 결제·1월 구매확정은 2026년 2기가 아닌 2027년 1기, 결제일·정산일 아닌 구매확정일 공급시기·국세청 예규 3건, 스마트스토어 세금신고기준일·자동확정 8일·쿠팡 매출인식일 배송완료+7일·주정산 70/30·배달앱 주문·배달일과 3·4·5영업일, 홈택스와 판매자센터가 12월 말~1월 초에 어긋나는 3가지 이유(기준일·판매대행 자료 1.16·연말 이월과 반품)·확인 4단계, 주문 6건 726,000원 → 2기 165,000원 + 1기 506,000원 검산) — https://no-office-work.github.io/guides/seller-year-end-order-vat-cutoff.html
- 간이과세자 vs 일반과세자 전환 기준 — 연매출 1억 400만원·세금계산서·재고매입세액 판단법 (직전 연도 공급대가 1억 400만원·부동산임대 4,800만원, 다음 해 7월 1일 전환·통지 6월 11일, 4,800만원 세금계산서 발급 의무와 문서 10% vs 신고 1.5%, 도매업 겸영 시 다음 과세기간부터 배제, 재고매입세액 재고금액×10/110×0.945(3,300만원 → 2,835,000원)·재고품등 신고서, 일반→간이 재고납부세액 10%×0.945, 마진율 11.64%(매입률 88.36%) 손익분기, 2026년 매출 1억 500만원 → 간이 64,000원 vs 일반 2,622,182원, 간이과세 기준 2억원 개정안은 심사 중) — https://no-office-work.github.io/guides/seller-tax-type-switch-vat.html
- 오픈마켓 부가세 매출과 홈택스 카드·현금영수증 자료 중복 막는 대조법 (신용카드·제로페이 / 판매(결제)대행 / 현금영수증 세 자료의 제출자·기준일, 중복 5곳, 판매자센터 8,404,000원 vs 홈택스 7,810,000원 차이 594,000원을 기간 경계·네이버 할인지원금으로 닫는 검산, 신고서 카드·현금영수증 발행분(부가세 포함)과 기타(정규영수증 외) 공급가액 입력, 1월 17일경 제공 시점) — https://no-office-work.github.io/guides/open-market-hometax-sales-reconciliation.html
- 스마트스토어·쿠팡 반품·취소 정산 차감과 부가세 — 구매확정 전후 4가지 경우 (구매확정 전 취소=매출 0, 구매확정 후 취소·반품은 반품완료일이 속한 과세기간에서 차감, 110,000원 한 건 정산 −102,707원·세금 −9,337원 검산, 반품배송비 기타 매출·수수료 환급 마이너스 계산서, 쿠팡 REFUND 건·70%·30%·정산차감, 12월 판매·1월 반품은 1월 25일 신고에서 줄지 않음, 간이과세 4,800만원 경계) — https://no-office-work.github.io/guides/seller-return-refund-settlement-vat.html
- 위탁판매·구매대행 부가세 신고 기준 — 총매출 신고 vs 마진(수수료) 신고 차이와 증빙 4가지 (국내 위탁판매=고객 결제 전액·도매처 세금계산서 매입공제, 해외구매대행=요건 4가지·증빙 4가지(주문내역·해외결제영수증·송장번호·정산내역) 갖추면 대행수수료만 매출, 일반 1,800,000원·간이 660,000원·해외 일반 1,514,000원·간이 0원·총매출 오신고 19,514,000원 검산, 현금영수증 의무발행·가산세) — https://no-office-work.github.io/guides/consignment-purchasing-vat.html
- 간이과세자 셀러 부가세 신고 — 소매업 15%·매입 0.5%·납부면제 4,800만원 계산 체크리스트 (공급대가 × 15% × 10% = 1.5%, 매입 공급대가 0.5%, 카드·현금영수증 1.3%·연 1,000만원, 납부면제는 그해·세금계산서 발급의무는 직전연도 4,800만원, 예정부과 7월 25일, 별지 제44호 신고서 칸 지도, 5,200만원 → 60,500원 검산) — https://no-office-work.github.io/guides/simplified-taxpayer-seller-vat.html
- 셀러 부가세 매입자료 정리 — 세금계산서·사업용카드·현금영수증 누락 막는 5단계 (플랫폼 수수료 계산서 구매확정 기준 다음 달 3영업일·쿠팡 윙 매입 계산서·네이버 광고 소진액 기준·비즈머니 충전전표 공제 불가·홈택스 사업용카드 최대 50장·지출증빙 현금영수증·불러오기 다음 달 11일·3중 대조 8개·일반 180,000원 vs 간이 9,900원 검산) — https://no-office-work.github.io/guides/seller-vat-purchase-records.html
- 스마트스토어 수수료 구조와 실제 마진 계산 — 주문관리(Npay)·판매수수료·배송비 (수수료 2종의 과금 대상, 옛 매출연동 2% 폐지 2025-06-02, 등급 5개 1.947~3.630%, 29,000원+배송 3,000원 영세 30,507원·일반 29,969원 검산, 빠뜨리는 4가지, 46.8%→36.0% 마진표, 원 단위 미확정 표시) — https://no-office-work.github.io/guides/smartstore-fee-margin.html
- 스마트스토어·쿠팡·배달앱 정산 통합 엑셀 장부 — 1월 부가세·결산 전 한 시트로 합치기 (기준일·수수료 포함 여부·할인 주체·유보금 4가지 충돌, 공통 12열+현장수령 1열, 스마트스토어·쿠팡·배민·요기요·쿠팡이츠 원본 열 매핑, XLOOKUP·SUMIFS·COUNTIFS 수식 5개, 총매출 17,050,000→통장 12,350,000이 0원으로 닫히는 가상 예시) — https://no-office-work.github.io/guides/multi-channel-settlement-ledger.html
- 배달앱 부가세 신고 — 배민·요기요·쿠팡이츠 총매출과 정산 입금액 차이 4가지 (결제수단 바로결제·만나서결제·수수료와 부가세·앱 부담/내 부담 할인·3·4·5영업일 정산과 월말 이월, 홈택스 중복 방지 8개, 가상 예시 검산) — https://no-office-work.github.io/guides/delivery-app-vat-sales-vs-settlement.html
- 쿠팡 부가세 신고·수수료 세금계산서 대조 — 윙 매출자료와 정산금 차이 4가지 (매출인식일·판매수수료+판매자서비스이용료 계산서·주정산 70%·30% 유보·홈택스 칸·가상 예시 검산) — https://no-office-work.github.io/guides/coupang-vat-sales-vs-settlement.html
- 스마트스토어 부가세 매출 vs 정산 입금액 차이 — 홈택스 신고 전 대조할 4가지 (세금신고기준일·수수료 세금계산서·스토어 쿠폰/할인지원금·배송비 변동·구매확정 후 취소, 가상 예시 검산) — https://no-office-work.github.io/guides/smartstore-vat-sales-vs-settlement.html
- 쿠팡 정산 지급보류·마이너스 정산 — 0원이 뜬 회차에 먼저 볼 곳 (약관 제8조 보류 사유 7가지·7일 소명·최종지급액 D+E−F·광고비·반품·물류비 차감 대조) — https://no-office-work.github.io/guides/coupang-settlement-hold-minus.html
- 스마트스토어 정산일 — 정산예정금과 입금액이 다른 이유 5가지 (정산 미확정건·자동 구매확정 8일·28일·배송비 전체 종료·혜택정산·7단계 체크리스트) — https://no-office-work.github.io/guides/smartstore-settlement-date-gap.html
- 부가세 신고 준비 — 셀러가 1월 25일까지 만드는 표 3장 (매출장·매입장·증빙 분류표, 국세청·법령 원문 확인) — https://no-office-work.github.io/guides/vat-filing-prep.html
- 배달앱 3사 정산서 합치기 — 배민·쿠팡이츠·요기요 숫자가 안 맞는 8가지 이유 — https://no-office-work.github.io/guides/delivery-app-settlement.html
- 쿠팡 로켓그로스 정산 — 70%만 들어오는 이유와 물류비 4종 대조 순서 — https://no-office-work.github.io/guides/coupang-rocketgrowth-settlement.html
- 스마트스토어 정산내역·주문내역 대조 — 열 맞추기 표와 차액 수식 — https://no-office-work.github.io/guides/smartstore-settlement-reconcile.html
- 쿠팡 마진율 계산 — 부가세·반품비·광고비 빠뜨리지 않는 순서(판매자배송·로켓그로스 10줄 마진표 포함) — https://no-office-work.github.io/guides/coupang-margin-vat.html
- 쿠팡 정산서·주문내역서 대조 — 열 맞추기 표와 차액 수식 (XLOOKUP/VLOOKUP·100원 넘는 차액만) — https://no-office-work.github.io/guides/coupang-settlement-check.html
- 스마트스토어·쿠팡 정산 금액이 내 계산과 다른 이유 5가지 — https://no-office-work.github.io/guides/margin-settlement.html
- 쇼핑몰 주문·정산 엑셀 합칠 때 가장 많이 틀리는 3가지와 자동 점검법 — https://no-office-work.github.io/guides/excel-settlement.html
- 반품·교환 비용이 새는 곳 5가지 — https://no-office-work.github.io/guides/return-cost.html
- 택배비 계산 방식 — 크기·중량 중 큰 값, 세 변 합 구간, 제주 항공료·도선료 — https://no-office-work.github.io/guides/shipping-cost-calculation.html
- 택배 청구서에서 먼저 볼 3가지 — 규격 구간·복수물품 할인·도서산간 — https://no-office-work.github.io/guides/parcel-invoice-check.html
- 반품·교환 왕복 택배비, 어디서 새는지 점검하는 방법 — https://no-office-work.github.io/guides/parcel-return-loss.html
- 추가운임·부피무게·도서산간 할증, 청구서에서 점검하는 법 — https://no-office-work.github.io/guides/parcel-surcharge-audit.html
- 택배 단가 재계약 전 정리할 5가지 지표 — https://no-office-work.github.io/guides/parcel-rate-negotiation.html
- 운송장·발주서 자동화 — 복붙이 오배송이 되는 자리 4곳 (스마트스토어·쿠팡·카페24 업로드 조건) — https://no-office-work.github.io/guides/shipping-invoice-excel.html

**사무·소상공인**

- 직장인 투잡·개인 셀러 건강보험료 피부양자 탈락·지역가입자 전환 기준 총정리 — 사업자등록·사업소득 1원·500만 원 기준과 부가세/종소세 차이 (합산소득 2,000만 원 이하·사업자등록 있으면 사업소득 1원부터·미등록은 사업소득금액 500만 원 이하·주택임대소득 예외 없음, 건보료는 부가세 매출이 아닌 5월 종합소득세 신고 사업소득금액 기준으로 11월분부터 반영, 직장인 투잡은 보수외소득 2,000만 원 초과분에만 보수외소득 월액보험료 24,000,000원→월 27,115원, 피부양자 탈락 후 지역가입자는 7.19%·재산 211.5원·1억 원 공제로 월 206,733원, 폐업 조정은 소득 정산부과 동의서·해촉증명서) — https://no-office-work.github.io/guides/seller-health-insurance-dependent-loss.html

**재고·자동화**

- 재고 관리 엑셀, 처음 만들 때 기준 3개 (안전재고·재주문점·과재고) — https://no-office-work.github.io/guides/inventory-excel.html
- 재고관리 프로그램 — 1만 원 양식과 30만 원 맞춤 사이, 셀러가 막히는 3곳 — https://no-office-work.github.io/guides/inventory-management-excel.html
- 구글시트로 처음 자동화할 때 순서 4단계 — https://no-office-work.github.io/guides/sheet-automation-first-step.html
- 컴퓨터를 꺼 둬도 매일 아침 정산표가 메일로 오는 구글시트 자동 실행 세팅법 — https://no-office-work.github.io/guides/apps-script-trigger.html
- 엑셀 매크로 없이 반복표 자동화 — 보안 경고·파일 깨짐 없이 쓰는 3가지 방법 — https://no-office-work.github.io/guides/no-macro-excel-automation.html
- 업무 자동화 외주 맡기기 전에 — 크몽 가격·수정 횟수·실패 피하는 5가지 기준 — https://no-office-work.github.io/guides/work-automation-cost-guide.html

**CS·원고**

- 쇼핑몰 CS 문의·리뷰, 120건 기준 8가지 유형으로 자동 분류하는 법 — https://no-office-work.github.io/guides/cs-classification.html
- 블로그·인스타 원고 검수, 카톡 대신 승인 대시보드로 끝내는 5단계 — https://no-office-work.github.io/guides/content-approval.html

**예약·일일보고**

- 병원·학원·매장 예약 명단 엑셀 정리 — 리마인드 대상 자동 추출법 — https://no-office-work.github.io/guides/clinic-academy-reservation-excel.html
- 지점·담당자 일일 마감 보고, 1장으로 자동 취합하는 구조 — https://no-office-work.github.io/guides/daily-report-automation.html

## 실제로 돌려 본 데모 4종

- **주문·정산 자동 정리** — 가상 주문 1,330행을 0.14초에 점검해 확인 필요 50건·확인이 필요한 차액 158,492원(차액 12건 32,600원 + 정산서에만 있는 주문 4건 125,892원)을 남깁니다. 결과 엑셀 7시트 내려받기 가능. https://no-office-work.github.io/demo1-order-settlement/out/report.html
- **콘텐츠 원고·승인 대시보드** — 원고 생성 → 자동 점검 → 사람 승인 → 예약 발행. https://no-office-work.github.io/demo2-content-dashboard.html
- **CS·리뷰 자동 분류** — 문의·리뷰 120건을 8유형으로 나누고, 홀드아웃 40건 정확도 92.5%, 자동 발송 0건(발송은 사람이). https://no-office-work.github.io/demo3-cs-classifier/out/report.html
- **예약·일일보고 취합** — 예약 대장 24건에서 안내 대상 추출, 지점 보고 1장 취합. https://no-office-work.github.io/demo4-office-report.html

데모 수치는 모두 가상 데이터로 돌린 결과이며 실제 고객사 데이터가 아닙니다.

## 유료 (모두 부가세 포함 단일가 · 크몽 결제)

- **9,900원 디지털 상품 4종 (리틀리·크티)** — ① 정산 대조 시트(주문 60건·정산 80줄) ② 문의·리뷰 8유형 분류(문의 40건, AI 안 씀) ③ 2027 직장인 업무·연차·경비 대시보드 ④ 견적서·거래명세서·발주서 한 파일 자동 계산 3종 세트. 각 엑셀 1개 + 사용 안내. 매크로·설치 없음. 리틀리 https://litt.ly/noofiice · 크티 https://ctee.kr/place/noofficework (원고 검수 시트는 현재 판매 상품에 없습니다.)
- **정산·마진 키트 19,000원 (리틀리)** — 완성 엑셀 2종(주문·정산 대조 7시트·수식 500행 / 마진·손익분기 ROAS 7시트·상품 80개) + 10분 세팅 가이드 PDF(A4 5쪽) + 체크리스트 12항목. 리틀리(https://litt.ly/noofiice)에서 카드로 결제하면 바로 내려받습니다. **안 되는 것**: 채널 원본 자동 취합·정기 실행 없음(직접 붙여넣기), 수정은 수식 오류만.
- **쿠팡 정산 대조 미니팩 49,000원** — 미정산·차액·수수료 과다만 뽑는 엑셀 + 가이드 PDF + 스크립트 + 세팅 1회 + 내 파일 1회 대조·해석. 파일만 19,000원. 크몽: https://kmong.com/gig/908254 (결제 확인 후 영업일 2일). **안 되는 것**: 쿠팡 윙 로그인·자동 수집·API 연동, 통장 입금 대조, 회수 대행, 절감 보장, 로켓그로스(별도 상담).
- **재고 취합·안전재고 알림 59,000원** — 채널별 판매를 한 표로 모아 안전재고·재주문점을 계산하고 품절 위험·발주 필요만 추출. 엑셀 + 가이드 PDF + 스크립트 + 세팅 1회. 파일만 19,000원. **안 되는 것**: 수요예측·채널 연동·재고 실사·발주 결제 대행, 품절률 개선 보장.
- **1단계 49,000원** — 주문·정산 엑셀 자동 취합(채널 2곳 원본 그대로 넣으면 한 표로, 정산서 대조까지) · 3영업일. **안 되는 것**: 정기 자동 실행 없음, 문의 분류 없음, 채널 3곳 이상은 상담 후 견적.
- **2단계 99,000원** — 문의·리뷰 8유형 자동 분류 + 답변 초안(발송 버튼은 대표님이) · 5영업일. **안 되는 것**: 자동 발송 없음, 정기 실행 없음.
- **3단계 190,000원~** — 정기 자동 실행 + 실패 알림(구글시트 트리거 또는 윈도우 작업 스케줄러) · 5영업일. **안 되는 것**: 작업 1개 기준(추가 1개당 5만 원), 약관 위반 자동화 미제작, 유지보수 월 50,000원 별도.
- **소상공인 자동화 49,000원~** — 예약 정리·안내문자·일일보고 엑셀. 병원·학원·부동산·사무실. https://no-office-work.github.io/office.html · 1단계는 크몽 https://kmong.com/gig/908279 (영업일 3일, 2·3단계는 메일 상담)
- 선택: 유지보수 월 50,000원 · 긴급 납품은 별도 협의
- 첫 3건은 납품 후 2주 안에 **다음 달 정산서 1회를 추가 대조**해 드립니다(하자 수정 14일과 별개). 2026-12-18 기준 신규 첫 3건 자리 남아 있음.
- 결제: 크몽 — 쿠팡 정산 대조 908254 · 주문·정산 취합 905853 · 예약·일일보고 908279. 또는 디지털 상품은 리틀리(https://litt.ly/noofiice) · 크티(https://ctee.kr/place/noofficework). 결제는 카드·간편결제로 받고 크몽 밖 계좌 안내는 하지 않습니다. 현금영수증 발행, 직전연도 공급대가 4,800만원 미만 간이과세자라 세금계산서 발급 대상이 아닙니다.
- 디지털 상품 5종 요약: 정산 대조 9,900 · 정산·마진 키트 19,000 · CS·리뷰 8유형 9,900 · 2027 직장인 대시보드 9,900 · 견적서·명세서·발주서 3종 9,900.
- 노코드 구글시트 3종(리틀리·크티): 1-A 키워드 새 글 알림 29,000 · 1-B 환율·시장지표 일일 기록 19,000 · 2종 세트 39,000. 웹수집 스타터 키트 49,000원(파이썬 템플릿)은 https://no-office-work.github.io/webdata.html

셀러 전용 안내: https://no-office-work.github.io/seller.html
소개서(PDF, A4 3쪽): https://no-office-work.github.io/portfolio.pdf

## 결제·증빙

결제는 크몽(또는 리틀리)에서 카드·간편결제로 하고, 표시 금액은 부가세 포함입니다. 증빙은 **지출증빙용 현금영수증**을 발행합니다. 직전연도 공급대가 4,800만원 미만 간이과세자라 **세금계산서 발급 대상이 아닙니다**(4,800만원 이상이면 간이과세자도 발급 의무). 상품·납기·환불 조건은 계약서로 확정합니다.

## 문의

- 이메일: 212000@naver.com (상품·견적·무료 진단 모두 같은 메일로 받습니다)
- 상호: 우아 (사업자 정보는 사이트 하단 참고)

## 이 저장소에 대해

`no-office-work.github.io` 사이트의 GitHub Pages 배포본입니다. 올라가 있는 HTML·PDF·엑셀 파일이 곧 서비스되는 페이지이며, README는 배포 때마다 함께 갱신됩니다. 위 링크는 모두 배포본 기준으로 실제 열리는 것을 확인했습니다(2026-12-11).
