# 데일리 제약 뉴스 클리핑

매일 아침 제약 전문지와 정부 보도자료에서 기사를 모아 채점하고, **우리 회사 관련 10건 + 제약 시장 핫이슈 10건**을 보고서로 정리하는 Claude 스킬입니다.

## 구성
- [`daily-pharma-news-clipping/SKILL.md`](daily-pharma-news-clipping/SKILL.md): 스킬 지침(Context, Role, Rubric, Tools, Workflow, Guardrail)
- [`뉴스클리핑/`](뉴스클리핑/): 날짜별 클리핑 보고서와 보낸 기사 기록(`sent_log.md`)

## 평가 기준
회사 영향도 40 + 시의성 25 + 신뢰도 20 + 시장 화제성 15 = 100점

## 참고
보고서는 기사 요약과 원문 링크만 담고 있으며, 기사 저작권은 각 언론사에 있습니다.
