# 2. Areas — PARA: 영역

## 목적과 역할

**끝나지 않는, 지속적으로 관리해야 하는 책임 영역**을 관리하는 곳입니다. 프로젝트가 "완료 조건"을 가진다면, Area는 "일정 수준의 상태를 유지"하는 것이 목적입니다.

- 예: `건강`, `재무`, `직무 역량`, `가족`, `Vault 운영`
- Area에는 "마감일"이 없습니다. 대신 **유지해야 할 기준/표준**이 있습니다.
- Area에서 일시적 목표가 생기면 그 실행은 `1. Projects/`에서 별도 프로젝트로 진행합니다.

## 어떤 노트가 들어가는가

- **영역 허브 노트**: 해당 영역의 표준, 체크리스트, 루틴, 주기적 점검 항목
- **상태/지표 기록**: 주간/월간 리뷰, 측정값 로그
- **정책/원칙**: 이 영역에서 지키기로 한 규칙 (예: "매일 30분 운동")

## 작업 규칙

1. **Frontmatter**
   ```yaml
   ---
   type: area
   status: active | archived
   created: YYYY-MM-DD
   updated: YYYY-MM-DD
   tags: []
   ---
   ```
   Area에는 `due`가 **없습니다**. 마감이 붙으면 Project로 옮기세요.

2. **Area ↔ Project 관계**
   - Area는 상위 책임, Project는 그 책임을 달성하기 위한 일회성 실행 단위.
   - Project 노트의 `area:` 필드에서 역참조하면 Dataview로 "이 Area에 속한 프로젝트"를 쉽게 추출할 수 있습니다.

3. **Archive 시점**
   - 해당 책임이 더 이상 내 것이 아니게 되었을 때만 `4. Archive/`로 이동 (예: 역할 변경, 관심 철회).

## Claude Code에게

- "계속 관리해야 하는 것"처럼 들리면 Area로 유도. 마감이 붙은 실행은 Project로 분리 제안.
- Area 허브 노트는 대시보드 성격이므로, Dataview 쿼리로 관련 Project/Resource/Permanent 노트를 자동 집계하도록 설계하는 것이 좋습니다.
- 지식/통찰은 여기 쌓지 말고 `5. Zettelkasten/20. Permanent/`로 승격시킨 뒤 링크만 남기세요.
