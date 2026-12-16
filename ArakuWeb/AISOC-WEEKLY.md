# AISOC 주간보고

### 12/7(월) ~ 12/11(금)
```bash
12/7(월)

기록된 세션 활동 없음 (UTC/KST 경계 보정 후에도 매칭되는 로그 없음).

12/8(화)

- Teams 알림 신규 구현: Teams Workflows 웹훅으로 팀즈 채널 알림 발송 기능 구현 (DTO/Service/Controller), FR-CASE-002 반영(soarLandingUrl 랜딩), 테스트 API+권한(M000A013)+버튼 추가
- PowerAutomate 호출 시 PKIX 인증서 오류, EC2 curl은 되는데 springboot는 401 나는 문제 해결, FactSet 필드 순서(map 입력 순서 유지) 수정
- application-dev.yml/application-local.yml DB 접속정보 변경
- aisoc-spec 폴더 정리 후 FR-STR-002, FR-WEB-003, FR-CASE-003/008, FR-DASH-001/005/014/020 스펙 반영
- McpToolDetailModal.tsx Input Schema 기본 접힘 처리
- 대시보드 헬스체크 호출을 페이지 진입마다 → 5분 주기 백그라운드 체크로 변경

12/9(수)

- Spring Boot 배치 구현방식 조사 후 teams-alert.md 기반 알람 배치 구현(헬스체크/헌팅/조사 에스컬레이션 3종)
- 고급검색: 묶임 순서 표시, 불일치 조건 추가, 포함/일치/불일치(contains/equals/not_equals) 라벨링, 미만/초과 등호 표기
- 데이터 export 기능 전체 화면 확대 적용 (FR-EXP-002/006)
- 보안 점검: 로그의 클라이언트 IP 노출 방식 점검 → 신뢰된 프록시에서만 X-Forwarded-For 신뢰하도록 AppUtil.getClientIp() 수정
- FR-FB-001(Analyst 판단→SOAR 종결 결과 영역 분리), FR-FB-002, FR-HA-001/006, FR-IA-009, FR-WEB-002, FR-MCP-004/008, FR-COM-003 반영
- 다른 Claude 세션과 크로스세션 협업으로 FR-WEB-002/FR-FB-002 간 FE 반영 누락분(안내문구, data-fix 태그) 보완
- 세션 타임아웃/동시세션 DB 설정 변경 후 로그인 시 좌측메뉴 미노출 버그 수정
- OpenCTI 수집/헌팅 3종 문서(즉시수집/환경수집·Gate예약/기간지정 수동헌팅) 내용 논의

12/10(목)

- FR-HA-002(Gate 스케줄 시간 @Value 설정값 주입)/003/007, FR-IA-006, FR-MCP-006 반영
- 조사반복 한도 설정: config_key 하드코딩 제거하고 서비스단 분기 처리로 리팩터링, 미등록 시 노출되는 에러 메시지를 실제 원인으로 교체, UI 기본 접힘+화살표 위치 조정
- Sidebar.tsx 로고+타이틀 클릭 시 대시보드 랜딩, 그룹 접고펼치기 추가
- FR-DASH-901: 샘플데이터 파일 제거해도 동작하도록 BE 보강, Verdict 분포 7일 추이 위젯 구현(범례 가로배치, TPI/TPNI/FP 순 정렬), LLM 사용량 7일 추세 권한행(M000A015) 추가
- (업무 외) 오사카 여행 일정(OSAKA.md) 동선 조정 — 리버크루즈/오도리타코, 신사이바시 규카츠 마코

12/11(금)

- FR-MCP-901 반영 중 aisoc-web/AGENTS.md의 프롬프트 인젝션 의심 문구를 팀메이트 세션이 보고 → 스펙과 다른 구현 롤백 후 재작업
- FR-STR-901/902 반영 (조사전략 화면 category 카드화 등, 분석 전용 세션과 교차검증)
- hunting 페이지 레이아웃 정리(OpenCTI 즉시수집 버튼/결과 통합, 기간헌팅 탭 삭제 및 버튼화), Hunting 일일보고서 상세 API 변경 반영
- review 페이지 # 컬럼 삭제 + 헤더 전체 클릭 정렬 기능
- 대시보드 위젯 위치 변경 기능, WidgetPickerModal에 기존 위젯 추가 지원
- Investigation 상세 모달 탭 구성 개편(ivst-modal-tab.md 기반)
- 권한관리 화면 parentCode 그룹핑+접고펼치기(다른 세션 구현, tsc 통과) 후 매핑/미매핑 메뉴 정렬 순서 통일, 기본/테스트 권한 비활성화 SQL 추가
```

### 11/30(월) ~ 12/4(금)
```bash
11/30(월)

- aisoc-web: 대시보드(page.tsx) LLM사용량 영역 호출건수/입력토큰/출력토큰에 1000단위 구분기호(콤마) 적용
- formatCount를 lib/format.ts에 재사용 가능한 함수로 분리
- README.md 패키지구조 섹션 최신화

12/1(화)

- 버그 수정: PATCH /api/tools/active가 200으로 응답하지만 프론트에서 Unexpected end of JSON input 에러 발생 → 수정, 동일 패턴을 downloadFile에도 적용
- 좌측 메뉴 개편: Sidebar.tsx를 운영(대시보드/검토대기/Investigation/Hunting) · 설정(MCP Tools/조사전략/분류매핑) · 관리(사용자목록/권한설정/활동로그조회) 3개 그룹으로 재구성 + 메뉴별 아이콘 추가(권한설정은 방패 아이콘)
- 커스텀 대시보드: sendmessage 참고 디자인을 /test 임시 페이지에 먼저 반영 후 검증 → 문제없어 메인 page.tsx로 승격(테스트 메뉴/퍼미션 행 정리 포함)
- 검토대기/Investigation/Hunting/MCP Tools/조사전략/분류매핑/사용자/권한관리/활동로그조회 각 화면에 안내 설명글 추가, TraceDetailModal/InvestigationDetailModal/HuntingDetailModal/FindingDetailModal에 BreadCrumb 추가(티켓ID 또는 상세명 노출)
- review/page.tsx 검토 컬럼을 버튼+모달 방식으로 변경, users/logs 테이블 row 클릭 시 모달 노출
- 권한관리(permissions) 역할 추가/수정/삭제 기능 구현(FE+BE)
- 작업 내용 JMWORK.md에 기록

12/2(수)

- 대시보드 "지금 처리할 것 > 실패한 Investigation(최근 7일)" 영역 및
- HuntingDetailModal/InvestigationDetailModal/RoleFormModal/TraceDet시 닫히는 현상 수정(의도치 않은 닫힘 방지)
- (부수) 로컬 PostgreSQL/pgAdmin4 접속 오류 트러블슈팅
- 작업 내용 JMWORK.md에 기록

12/3(목)

- 로그인 실패 로깅: 비밀번호 오류/승인 미처리/Entra 연동 실패 3가지  조회 화면에서 상태(status)로 구분 + 상태별 색상 표시
- 대시보드 증감률 기능: Investigation/Hunting 현황, LLM사용량, 심각 기간 대비 증감률(%)·건수 비교 표시(전체기간 필터시 숨김)
- LLM사용량/심각도별 처리시간 영역에 CSV/JSON/XLSX 다운로드(+권한 추
- DashboardService private 메소드 this. 명시 및 한글 주석 보강
- 대시보드 "직접입력" 날짜를 캘린더 UI로 변경(사용자목록 화면 캘린더
- MCP Tools 목록을 분류매핑처럼 "활성 항목만 기본 노출 + 비활성포함 거
- 배포 관련: EC2 환경 HTTPS 인증서 생성 스크립트 작성, server.mjs 관Hunting설정 메뉴 신규 추가: Gate 통과 IOC 내부 로그 대조 기간(look  설정값 연동, 설명글 위치 조정대시보드 위젯/운영현황 메뉴(대형 작업 시작): AI_SOC_요구사항_정리.13 기반으로 7개 위젯 생성 + 위젯 클릭 시 상세로 드릴다운되는"운영현황" 메뉴 신설(백엔드/프론트 병렬 작업으로 자정 넘어 12/4까

12/4(금)

- 운영현황 메뉴 마무리: opsMetrics.tsx/page.tsx 등 한글 주석 보강, 대시보드 신규 항목 클릭 시 운영현황으로 드릴다운 + 선택한 필터(기간/심각도 등) 함께 전달, 로딩 완료 후 해당 영역으로 스크롤 이동 처리, 필터 체크박스/셀렉트 변경 시 자
- 통합검색 메뉴 신규 구현: AI_SOC_요구사항_정리.md FR-EXP-001,2,3 기ing 통합 탭 검색 화면(FE+BE), 이후 탭별 컬럼 기반 추가조건 필터 및상세모달 텍스트 조건 검색 기능 확장(심각도 대소문자 불일치 버그 수
- 저장된 뷰 공유 기능: 통합검색 저장뷰에 공유 버튼 추가 → 사용자 검  로그인 시 해당 뷰 노출(ShareViewModal에 닫기(X) 버튼 추가, 배경클릭
  닫힘은 방지)
- CSV/JSON/XLSX 내보내기 컬럼 선택 기능 착수

---작업 흐름상 운영현황(12/3~12/4)과 통합검색(12/4)은 백엔드/프론트를   작업이었고, 나머지는 UI/UX 다듬기·버그 수정 위주의 소규모작업들이었습니다.
```

### 11/23(월) ~ 11/27(금)
```bash
11/23(월)
- Finding 검토 결정(승인/반려) → Hunting API 실제 연동 구현(성공/실패 응답별 처리, 실패 시 롤백).
- 로컬 테스트 중 버그 3건 발견·수정: .next 캐시 문제(login 404), operation_id 타입 캐스트 누락
, httpcore5 버전 불일치로 인한 런타임 에러.
- Hunting decision 재전송(resend) 리팩토링 — 기존 operation_id 있으면 재사용.
- 미해결: 실제 Hunting 토큰 미반영, 재빌드/재테스트 미확인.

11/24(화)
- Hunting 결정 상태 조회 시 인증 헤더 안 보내던 버그 수정.
- table_3006.evidence 필드 스펙 문서화
, FindingDetailModal의 근거(evidence)를 raw JSON → 표 형태로 렌더링
, 요약/근거 탭 분리.
- 모달 4종(Finding/Hunting/Investigation/Log) 공통 UI 확장(전체화면 + X닫기 버튼).
- 대시보드 Investigation/Hunting 영역을 목업 기준으로 개편("최근 Hunting 일일 보고서 7일" 신규).

11/25(수)
- HuntingDetailModal에 "일일보고서" 탭 신규(IOC 대조/TI 보고서 구조화 렌더링 포함).
- Investigation 목록/상세 화면을 목업 컬럼 구조로 재구성(처리 경로, agent 판정 불일치 힌트 등).
이때 "추적조사/증거그래프"는 스키마에 데이터가 없어 의도적으로 보류.

11/26(목)
- Investigation "추적조사" 기능 백엔드 착수: run_kind/origin_run_id 스키마
, table_1007(증거그래프)/table_1008(추적결과) 신규 테이블, 추적조사 목록 API·증거그래프/추적상세 API 구현.
- 프론트는 기본조사 탭에 "추적여부" 컬럼과 탭 골격만 추가, 실제 그래프 연동은 다음날로 이어짐.

11/27(금)
- Investigation 추적조사/증거그래프 프론트 마무리: 그래프 렌더러(nvestigationDetailModal에 증거그래프 섹션
, 신규 TraceDetailModal 구현, 탭 간 왕복 네비게이션까지 전체 완료.
모달 패턴 통일: 전체 5개 모달 패널 폭 조정
, UserDetailModal/McplModal/StrategyForm/MappingForm을 동일한 "우측 패널 + 배경클릭 닫힘 없음" 패턴으로 통일.
- PasswordChangeModal 배경 클릭 닫힘 방지.
- eslint 10 업그레이드 검토했으나 eslint-config-next 호환성 문제
```

### 11/16(월) ~ 11/20(금)
```bash
11/17
- Entra ID "디바이스 조인" 개념 문의 답변 (Entra Joined/Registered/Hybrid Joined 차이,
Conditional Access 연관성, dsregcmd /status 확인법 안내)
- aisoc-web /hunting 페이지 "헌팅 요청" 탭 숨김 처리 (SHOW_REQUEST_TAB 플래그로 UI만 숨기고 로직은 보존, 초기 탭 "실행 결과"로 변경)
- server.mjs의 HTTPS_KEY_PATH/HTTPS_CERT_PATH 경로 의미(실행 cwd 기준 상대경로) 질의응답

11/18
- 분류매핑(table_1006) 관리 기능 설계 및 구현 — 목업("관리 > 분류매핑") 화면을 실제 기능으로 구현
  - 백엔드: 기존 InvestigationStrategyController/Service/Mapper에 메서드 추가 방식, DTO 5개,
엔드포인트 4개(list/detail/save/active), table_1006 LEFT JOIN table_1004로 "조사전략" 태그 서버 조인 구현
  - 프론트엔드: /mappings 신규 라우트, MappingForm.tsx, 토글 헬퍼, README 갱신

11/19
- 분류매핑 메뉴 노출 seed 추가(schema-web.sql에 M010, 권한 3종 부여)
- 전날 구현한 분류매핑 기능 최종 검증 — 백엔드는 정적 코드 리뷰(java/mvn 미설치 환경이라 런타임 검증 불가),
프론트엔드는 tsc/eslint/npm run build 전부 통과 확인
- 작업 중 JMWORK.md를 실수로 덮어써서 기존 이력을 날렸다가, 세션 트랜스크립트에서 11/17 마지막 버전을 복구해 원상 복구
```

### 11/9(월) ~ 11/13(금)
```bash
11/9(월)

- aisoc-web 주석 한글화: server.mjs, app/api/[...path]/route.ts, proxy.ts, lib/api.ts, lib/types.ts, app/login/page.tsx 등
영문 주석을 전부 한글로 번역 (로직 변경 없음).
- 미해결 이슈 확인: "회사계정으로 로그인" 클릭 시 ERR_CONNECTION_TIMED_OUT 발생 건 — 원인 미확정 상태로 사용자 회신 대기 중이었음.

11/10(화)

- UserMapper.xml의 updateUser 쿼리 수정 (confirm/passChange/init/tempPassChange 타입별 version 증가 로직 추가 등).
- UserService.createEntraLoginSession: Entra 최초 로그인 시 신규 유저 등록과 동시에 VIEWER 권한 매핑도 함께 insert하도록 보강.
- Entra(SSO) 계정의 일반 ID/PW 로그인 차단: SSO로 생성된 계정은 password_hash가 없어 ID/PW 폼으로는 로그인 불가
— 이를 버그가 아닌 설계상 동작으로 확인하고, 전용 안내 메시지("회사 계정으로 로그인 버튼 이용 요청")를 던지도록 수정.
프론트 수정 없이 기존 에러 메시지 렌더링 로직으로 처리됨.

11/11(수)

- SSO 사용자에게 "비밀번호 변경" 버튼 숨김: UserSession에 sso 필드 추가
→ Entra 로그인 시 true로 세팅
→ 프론트 AuthInfo.sso로 전달
→ (authed)/layout.tsx 헤더에서 조건부 렌더링.
- .env.production.local의 API Base URL을 운영 퍼블릭 IP(13.209.123.164:3000)로 수정.
- Hunting/MCP 헬스체크 실연동: 기존 더미 응답(/api/ht/health, /api/mcp/health)을
실제 백엔드 상태 체크로 교체(TestService 메서드 추가, YAML 헬스 URL 오타 2건 수정 포함).

11/12(목)

- EC2(systemd) 환경에서 Entra ID SSO 테스트 중 DEPTH_ZERO_SELF_SIGNED_CERT 에러 최초 보고.
이 시점엔 트레이스 로그 없이 일반적 원인 후보만 제시하고 로그 공유 요청.

11/13(금) — 가장 작업량 많은 날

- DEPTH_ZERO_SELF_SIGNED_CERT 근본 원인 해결: Next.js rewrite 프록시(httpxy)가
secure 옵션 미지원으로 rejectUnauthorized를 강제 true 처리하는 게 원인
→ 효과 없던 NODE_TLS_REJECT_UNAUTHORIZED=0 제거, 대신 NODE_EXTRA_CA_CERTS로 백엔드 self-signed cert를 신뢰 CA로 등록.
- 2차: SAN 누락 에러 → cert에 subjectAltName 없어서 발생, IP SAN 추가하여 재발급 안내.
- 3차: ECONNREFUSED → keystore alias 불일치
→ key-alias: aisoc 설정값과 keystore export 시 -name 값 불일치가 원인, alias 맞춰서 재생성.
- Entra Redirect URI 확인: 실제 등록해야 할 콜백 경로는 /oauth2/authorization/entra가 아니라 /login/oauth2/code/entra임을 확인.
- aisoc-web README.md 개발 내용 반영: TLS 설명 최신화,
커스텀 대시보드/MonitoringItemPicker 등 미문서화 기능 추가,
start:https 포트 설명 오류 수정.
- aisoc-no-okta README.md 개발 내용 반영 + schema.sql 파일 분리: README를 실제 코드와 전면 대조(설정 YAML 누락 항목 추가 등),
이후 사용자 요청으로 schema.sql을 schema-web.sql(table_0001~0008) / schema-agent.sql(table_0010 이상)
두 물리 파일로 분리, README·DB_DESC.md도 함께 갱신.
- 로그인 포트 증상 진단(수정 보류): ID/PW 로그인이 백엔드로 안 가는 것처럼 보이는 증상 — 프록시 구조상 정상 동작이며,
.env.local의 자기참조 포트(8081)가 실제 원인 후보로 추정됨. 사용자가 직접 원인을 찾아 추가 수정은 하지 않음.

미해결/후속 확인 필요 (11/13 기준)

- Entra 앱 등록에 올바른 Redirect URI 반영 후 실제 로그인 테스트 결과 미확인.
- .env.production.local의 퍼블릭 IP와 트레이스 로그상 프라이빗 IP 차이는 완전히 규명되지 않음(현재 설정과는 일치 확인됨).
- aisoc-web 로그인 포트 증상 — .env.local 값/백엔드 실행 프로필 조정 필요 시 추가 확인 필요.
```

### 11/2(월) ~ 11/6(금)
```bach
11/2(월) — Entra ID OIDC 로그인 통합
- Entra ID(Azure AD) OIDC 로그인 통합 작업 계속 진행 (계획 승인 후 구현)
- "오늘 작업후에 달라진 package구조나 내용들 aisoc-web / aisoc-no-okta의 readme.md에 반영해줘"

11/3(화) — 테스트 중 서버 운영 질문 + 새 기능 요청
- Entra ID 로그인 테스트 중: nohup으로 띄운 서비스의 로그 보는 법, PID로 프로세스 종료하는 법 질문
- "모니터링 대시보드 - 표시 항목 선택" 기능 요청 (메인 대시보드 표시 항목 체크박스 선택) → 계획 승인, 구현

11/4(수) — 커스텀 대시보드 데이터소스 확장
- "커스텀 대시보드 > 위젯추가 > 데이터소스 및 그룹기준에
지난주에 신규 추가된 investigation이랑 hunting에 대해서도 추가해주면 좋을것같아"
→ 계획 승인,
- 백엔드(CdashSourceRegistry/CdashDataMapper/CdashDataService)
- 프론트(catalog.ts/types.ts) 양쪽 구현

11/5(목) — 배포 전환, UI 수정, 방화벽/아키텍처 Q&A
- "백엔드랑 프론트엔드를 https로 리눅스 환경에서 백그라운드 실행하려면 어떻게 해야돼?
nohup 했더니 잘 안되는것 같아서 그거말고 다른 방법 찾아줘"
→ systemd 서비스 전환 (env 파일, 실제 경로/keystore 경로, npm 경로 확인 등 후속 질문 포함, 최종 정상 기동 확인)
- "HuntRequestForm.tsx 조회기간이 최대 30일 제한인데 캘린더에서 30일 → min/max 적용 완료
- "리눅스에서 공인 IP 확인하는법"
- 방화벽 신청 관련: 사설 IP 192.168.1.10, 백엔드 3000포트 기준으로
 Entra ID용 방화벽(아웃바운드)을 어떻게 신청하면 되는지
"302 리다이렉트 응답받는게 백엔드 springboot인데 3000포트가 인바운"
/ "사용자가 백엔드를 브라우저를 통해 바라본다는게 이해가 안된다"
- OIDC 리다이렉트 흐름(브라우저 직접 접근 이유) 설명
- Entra ID + 로컬 테이블(table_0001) SSO 병합 설계 제안 후
"이미 login.microsoft 페이지에 접근하면 어떻게 처리해야 하는지" 질문 → 기존
  핸들러(createEntraLoginSession)로 이미 자연스럽게 처리됨을 설명

11/6(금, 오늘) — 실제 접속 오류 "회사계정으로 로그인 클릭 시
 .../oauth2/authorization/entra로 이동ss-origin, 응답 시간 초과 에러
- cross domain 처리가 필요한지"
→ CORS 무관, 실제로는 타임아웃(포트 불일치 또는 인바운드 방화벽 누락 가능

# 백엔드가 실제 어느 포트에서 listen 중인지
sudo ss -tlnp | grep java
# 현재 NEXT_PUBLIC_API_BASE_URL 값 (프론트 .env 또는 systemd 환경변수 확인)
grep -r NEXT_PUBLIC_API_BASE_URL /home/ec2-user/aisoc-web-fe/.env* 2>/dev/null

- (지금) 11/2~11/6 질문 정리 요청
```

### 10/26(월) ~ 10/30(금)
```bash
10/26 (월) - 에이전트 관련 내용 web적용 준비
DDL 전달받아 내용체크

10/27 (화) — 커스텀 대시보드 + 모니터링 대시보드 신설
agent-web.html 전달받아 해당 내용을 aisoc-web으로 이식하는것으로 작업 진행!

- 프런트: app/(authed)/custom-dashboard/ 신규 — 대시보드 목록/상세 페이지
, 위젯 빌더 모달(WidgetBuilderModal), 위젯 카드/피커
, 위젯 타입별 렌더러(KPI/Note/List/Metric/Links) 및 편집기(editors/*)
, useCdashQuery 훅.
- 백엔드: CdashController/CdashDataController
, CdashMapper/CdashDataMapper(+XML), Cdash*Service
, CdashScreenRegistry/CdashSourceRegistry/CdashSpecValidator/CdashException 등 커스텀 대시보드 전용 패키지 신설.
- 모니터링 대시보드 DTO 다수 신설(DashboardMonitoringSummaryResDto, DashboardMonitoringRecentResDto
, DashboardHuntingStatusDto, DashboardInvestigationStatusDto, DashboardLlmUsageDto 등)
- 현황/추이/상세 화면 기반 작업.
- schema.sql 변경(백업 파일 schema.sql.bak.20261027162058 생성
- table_0007/table_0008 커스텀 대시보드 테이블 추가 추정).

10/28 (수) — 검토 대기(Review) 화면 + 조사(Investigation) 목록 백엔드

- 프런트: review/page.tsx + FindingDetailModal(검토대기 Finding 상세/승인·반려)
, HuntingDetailModal(모니터링 대시보드용 Hunting 상세)
, Sidebar.tsx 메뉴 갱신.
- 백엔드: DashboardController(검토대기 API)
, InvestigationController/InvestigationMapper(조사 목록)
, FindingReviewReqDto/DashboardReviewFinding*Dto/DashboardReviewInvestigationDto
/DashboardHypothesisDto/DashboardCaseEvidenceDto 등 DTO 다수
, MenuResDto, WebConfig/AppConst, UserService/UserMapper 수정.
- application-{local,dev,prod}.yml 프로필 설정 변경.

10/29 (목) — MCP Tools / 조사전략 / Hunting 요청 등록

- 프런트: tools/page.tsx + McpToolDetailModal/ToggleSwitch/mcpToolActive.ts(MCP Tool 관리)
, strategies/(조사전략 관리 메뉴 신설) StrategyForm/BasicToolsEditor/FollowupToolsEditor/strategyActive.ts
, hunting/HuntRequestForm.tsx(Hunting 요청 등록), InvestigationDetailModal
, 공용 confirmToast.tsx/lib/types.ts 갱신.
- 백엔드: McpToolController/McpToolService/McpToolMapper
, InvestigationStrategyController/Service/Mapper(신규), HuntingController/Service/Mapper
, 관련 DTO 전부(Strategy*/McpTool*/Hunting*) 신설. 거의 모든 MyBatis Mapper XML 동시 수정.
- schema.sql 추가 변경(MCP Tool table_5001, 조사전략 table_1004, M008/M009 메뉴·권한 seed 등).

10/30 (금, 오늘) — 마무리 및 문서화

- strategies/StrategyDetailModal.tsx 추가
, strategies/page.tsx/investigation/page.tsx/logs/page.tsx/app/(authed)/page.tsx 소소한 수정.
- aisoc-web/README.md, aisoc-no-okta/README.md 문서 정리 — 패키지구조/주요 API/데이터베이스 섹션 최신화
, schema.sql → schema-web.sql(table_0001~0008) / schema-agent.sql(table_0010+) 분리 반영
, M001(커스텀 대시보드)·M000A005~008(모니터링 대시보드 API) 권한 코드 문서화.

한 줄 요약: 화~목 3일간 커스텀 대시보드 → 검토대기/조사 목록 → MCP Tools/조사전략/Hunting 요청까지
신규 화면 5~6개를 백엔드·프런트 풀스택으로 순차 구축했고, 금요일은 마무리 수정과 README 문서화로 마감했습니다.
```

### 10/19(월) ~ 10/23(금)
- BE
```bash
월요일 (10/19) — 핵심 구현 콘텐츠 반영
- DashboardMapper.xml, HealthMapper.xml/LogMapper.xml/UserMapper.xml 작성
- pom.xml에 lombok/commons-codec/commons-csv/poi-ooxml/p6spy 의존성 추가
- schema.sql에 table_0001~`table_0006` 전체 스키마 반영
- 더 이상 쓰지 않는 레거시 9개 파일(ExternalTodo*, SampleItem*, ItemController 등) 삭제,
schema.sql에서 external_todo 테이블 제거
- 프로젝트 상위 폴더의 불필요한 aisoc/aisoc-fe/관련 zip 삭제 (나머지는 참고자료라 보존)
- README.md 신규 작성
- application.yml 기본 프로필 dev→local, mybatis.type-aliases-package 오류 수정
- application-local.yml 신규 추가, application-dev.yml에서 spring.sql.init.mode: always 제거
- README를 위 변경사항에 맞춰 동기화

화요일 (10/20)
- "빌드랑 컴파일이 정상적으로 되는지 확인해줘"
 → 샌드박스에 JDK17/Maven 포터블 설치해서 mvn compile 실행, BUILD SUCCESS 확인
(의심했던 lombok 1.18.46도 실제 존재해서 문제없음)
- Entra ID 연동 관련 질문: 연동 시 필요한 것, 표준 방식(OIDC 리다이렉트 vs ROPC),
로그인 폼에서 로컬 테이블 미존재 시 Entra ID 연동하는 아이디어 검토
→ 아직 가이드 문서가 없어서 구현은 보류하기로 결정
 (스키마의 entra_object_id/entra_upn/confirm_yn은 이미 준비돼 있음)

수요일 (10/21) — EC2 배포 관련 Q&A
- GitHub에 올라간 소스를 EC2에서 기동하는 절차 안내 (Java/Maven 설치, clone, build, DB 스키마 적용,
프로필/Jasypt 환경변수, 실행, 보안그룹)
- 잘못 clone한 폴더 삭제 방법(rm -rf) 안내
- mvn: command not found 해결 (OS별 Maven 설치 명령 안내)

목요일 (10/22) — 코드/설정 수정
- DashboardController.getActivityLogList()
 → getUserWeeklyAccessUrlList() 메소드명 변경
- application.yml 변경사항 반영:
jasypt.encryptor.password 기본값 제거(환경변수 필수화),
server.port: 8080 블록 제거,
README 동기화

금요일 (10/23) — 오늘
- 이번 주 질문 전체 정리 요청 (지금 이 답변)
```
- FE
```bash
월요일 (10/19)
- /users 액션 컬럼에 비밀번호 초기화 기능 추가: 버튼 줄바꿈 노출, POST /api/user/pass/change(changeType: init) 호출,
초기화된 사용자가 로그인 시 tempPassYn=Y면 비밀번호 변경 모달 팝업 처리
- 대시보드 연결상태 체크 호출 간격을 30초 → 5분으로 변경
- /users 목록에 /logs와 동일한 페이징 적용
- 로그인 returnUrl 적용 (미인증 상태로 특정 경로 접근 시
 /login?returnUrl=...로 리다이렉트 후 로그인 완료 시 원래 경로로 복귀)
- /users에 백엔드 검색 결과 노출, 생성일자/마지막로그인일자/승인일자 선택 + From/To 기간검색 추가,
초기화/검색 버튼 추가, CSV/JSON/XLSX 다운로드 버튼 추가(백엔드 /api/user/list/export 기준)

화요일 (10/20)
- /users 기간검색 라벨을 From/To와 같은 레벨에 추가 (JSX 가이드 제공)
- /users From/To 기본값을 "1주일 전 ~ 오늘"로 설정
- /users From 시간은 00:00, To 시간은 23:59로 기본값 변경
- handleResetPassword 성공 토스트 메시지를 "비밀번호를 1234로 초기화했습니다."로 변경
- VSCode에서 실행하는 방법 문의

수요일 (10/21)
- README 패키지 구조 섹션 추가 요청
- EC2에 GitHub에서 받아 배포/실행하는 방법 문의
- 그 실행 프로세스를 pm2 vs nohup으로 유지시키는 방법 후속 질문

목요일 (10/22)
- README 최상단 제목을 # AISOC_WEB_FE로 변경 + 세션 만료 시 로그인 화면에 토스트 메시지 노출 요청 (후속 README 반영까지)
- MCP 서버 / Hunting Agent / Investigation Agent 연동 아키텍처에 대한 자문 질문 (aisoc-web 작업 중 질문됨)

금요일 (10/23, 오늘)
- aisoc-web 관련 신규 요청은 없었고, 이후 aisoc-no-okta(백엔드)로 작업 초점이 넘어가
RestUtil.java 생성, README 업데이트, 제목 변경(# AISOC_WEB_BE) 작업이 진행됨

요청 대부분이 /users 페이지(검색/기간검색/페이징/비밀번호 초기화) 개선과,
완료 후 README 갱신 + aisoc-web.zip 반영이라는 동일한 패턴으로 이어졌습니다.
```

### 10/1(목) ~ 10/16(금)
- BE
```bash
 aisoc-no-okta.zip 파일 자체는 10월 1일 15:25에 디렉토리에 생성
```

- FE
```bash
10/1
- Next.js로 db-check-app 프로젝트 최초 생성(스캐폴딩) 및 zip 빌드
- 502 Bad Gateway 에러 디버깅
- route.ts에 /api/items 호출 추가 + page.tsx에서 목록 노출
- /api/regist로 데이터 등록 기능 + 등록 버튼 + 등록된 데이터 테이블 노출
- GET/POST route 파일을 하나로 통합(향후 다른 regist 추가 대비)

10/2
- 유저 테이블(web_user) DB 스키마 공유, zip 내용 분석 요청
- 로그인 연동 중 "userId를 서버에서 못받는" 문제 디버깅 질문 (이때는 미해결)

10/6
- (별도로 aisoc-no-okta.zip 분석 요청 - 백엔드 프로젝트 쪽 질문이라 aisoc-web 히스토리와는 무관)

10/7
- 스프링부트(localhost:8081) 세션 기반 인터셉터 권한 체크 구조로 바꿀 때 React 쪽 변경사항 문의 + 로그인 화면 연결 요청
- UserService/UserController/UserVo 코드 공유하며 로그인 세션 디버깅
(JSESSIONID는 생기는데 값이 null
 → 세션 setAttribute 확인
 → 쿼리 로그 → 최종 로그인 응답 JSON 확인까지 단계별 디버깅)
- 결과를 db-check-app.zip에 반영

10/8, 10/12 (백엔드 디버깅 병행)
- ActivityLogInterceptor 생성자 오류,
권한-메뉴 매핑 조회 쿼리 등 백엔드(aisoc) 쪽 디버깅 질문들 (아이소크웹과 연동되는 백엔드 작업)

10/12
- 권한관리: 최초 접근 시 권한목록 첫 항목 자동 클릭 + 미매핑/매핑 목록 10개 초과 시 스크롤 처리
- 전체 페이지 Tailwind 적용 요청

10/13
- 사용자 화면 검색필터 추가(통합검색: 아이디/이름/이메일/entra id, 승인여부, 활성여부)
+ 권한관리 검색필터(메뉴명) + 메뉴/API 리스트에서 permissionCode 제거
- 권한관리 매핑/미매핑 다중선택 일괄 적용 기능
- 활동로그 상세모달: session id/userid/front url/request url/header/param/body/ip/status/생성일 노출
 + JSON 필드 예쁘게 파싱
- 날짜필터 From/To + 시간 선택, 기본값 당일 0~23시, 30개씩 페이징 + 10/30/50/100 선택
- 페이징 최초 조회 시 0번 페이지로 떨어져 offset이 음수가 되는 버그 수정
- (병행) MyBatis 날짜 파라미터 처리, Postgres 페이징 쿼리 구현 등 백엔드 질문

10/14
- 활동로그조회: To 기본값 당일 23:59, 총 건수 bold+색상 강조, 페이징을 «‹ 1~10 ›» 형태로 변경
- 활동로그 CSV/JSON/XLSX 다운로드 기능 추가 + 백엔드에서 뭘 해야 하는지 문의
- 다운로드 파일명이 전부 download.json으로 저장되는 문제, Content-Disposition 처리 수정
- (병행) Spring Boot CSV/JSON export 구현, MyBatis Cursor already closed 에러 디버깅

10/15
- /api/items 목록 영역에도 CSV/JSON/XLSX export 기능 추가 요청 (동일 요청 재시도 포함)

10/16
- 메인화면 개편: "Backend Sample" 문구 삭제, API base URL 영역 삭제, 카드보드 형태로 전환
(① API/DB 연결상태 신호등 — /api/health, /api/db-check,
② 로그인 사용자 주간 URL 호출 막대그래프
- /api/dashboard/user/week, apexchart 사용), 메뉴명 "메인"→"대시보드"로 변경
- 로그아웃 버튼 왼쪽에 비밀번호 변경 기능 추가(/api/user/pass/change, currentPass/changePass 파라미터)
- /api/items CSV/JSON/XLSX export 기능 재요청 (중간에 "잠깐만" 중단 후 재진행)
```
