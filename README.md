# 이태균

결제와 주문이 어긋나거나, 수집 데이터가 버려지거나, 조회가 몇 분씩 걸리는 문제를 막고 고쳐 온 Java·Spring 백엔드 개발자입니다. (경력 3년+)

[이력서](https://taegyun1995.github.io/resume/) · [포트폴리오](https://taegyun1995.github.io/portfolio/) · [기술 블로그](https://gyunny.tistory.com/)

## 대표 작업
회사 코드는 비공개라, 설계와 검증 과정은 포트폴리오에 정리했습니다.

- **EZIS APM 진행 중 요청 진단과 수집 병목 개선** (위데이터랩, 납품 전): OpenTelemetry 전환을 이어받아, 요청이 끝나야 보이던 SQL과 스레드를 실행 중에 확인하게 함. 사내 부하 테스트에서 찾은 수집 서버의 수신 병목을 고쳐 1,000 TPS로 15분간 폐기 0건
- **PG 승인 후 저장 실패와 취소 응답 유실 대응** (위데이터랩): PortOne 결제에서 승인 처리가 끊기거나 취소 응답이 유실돼도 결제 상태가 어긋나지 않는 구조를 설계하고, 저장 실패 시 보상 취소와 웹훅 서명 검증은 운영에 반영
- **AI 에이전트 스킬로 12개 도메인 Modular Monolith 전환** (위데이터랩): 서브 에이전트가 7개 관점을 읽기 전용으로 분석하고, 파일 이동과 PR은 사람이 승인하는 AI 에이전트 스킬(Claude Code·Codex)을 만들어 12개 도메인을 API와 DB 변경 없이 같은 구조로 옮기고, 완료는 빌드와 테스트로 판정. 첫 도메인은 4일, 이후에는 빠르면 하루에 하나씩
- **MES·GoodsFlow 연동으로 생산·배송 수작업 자동화** (위데이터랩): MES와 GoodsFlow를 연동해 관리자가 하던 생산 상태 입력과 송장 발급, 배송 추적을 자동화
- **해양 대기질 월 조회 약 7분 40초 → 3.4초** (지오아이티): 실행계획으로 전체 스캔 원인을 찾아 조회 조건과 인덱스 조정

## 기술
Java · Spring Boot · Spring Data JPA · QueryDSL · MariaDB · PostgreSQL · OpenTelemetry · Testcontainers
