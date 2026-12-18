# CLAUDE.md (MatzipInsight 레포 루트에 복사해서 사용)

## 프로젝트
- MatzipInsight: 네이버 리뷰 크롤링 -> OpenAI 감성 분석 -> 워드클라우드 (Django). 상세 계획은 docs/계획.md.
- 사용자는 취업 포트폴리오용으로 개선 중. 한국어로 소통, 결과는 숫자 중심으로 보고.

## 규칙
- 작업 전 docs/계획.md를 읽고 단계 순서대로 진행. 단계가 끝나면 멈추고 보고. 단계 3(baseline 측정) 전에는 코드 수정 금지.
- 사용자의 복사본(Fork)에서 feat/portfolio-improve 브랜치로만 작업. 원본(matzipCloud)에는 push 금지. 복사본 push, 공개 설정 변경, 배포는 먼저 물어볼 것.
- API 키와 SECRET_KEY는 출력, 문서, 커밋에 노출 금지. OPENAI_API_KEY는 사용자가 .env에 직접 입력.
- 대량 API 호출 전에 예상 호출 수와 비용을 먼저 보고. 측정은 100개 규모.
- 리뷰 원문 데이터는 커밋 금지.
- 숫자는 지어내지 말고 스크립트로 측정. 평가 세트는 사용자가 직접 라벨링, 대신 채우지 말 것.
- 단계가 끝날 때마다 docs/작업로그.md와 docs/측정결과.md에 기록하고, 같은 파일을 C:\Users\82109\Documents\취업포트폴리오\matzipinsight\ 에도 복사.
