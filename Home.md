# 🌿 Branch 규칙
- **main**: 보호 브랜치 (직접 push ❌, 삭제 ❌, PR로만 변경)
- **develop**: 기본 브랜치, 모든 기능 개발은 여기로 merge
- **deploy**: 배포 브랜치, CI/CD(Jenkins) 트리거
- **feature/***: 개별 기능 개발 브랜치

---

# 📝 Commit 규칙
- 형식:
  ```
  Tag: Subject
  ```
  - **Tag**: `Feat`, `Fix`, `Docs`, `Style`, `Refactor`, `Test`, `Chore`
  - **Subject**: 50자 이내, 현재 시제, 마침표 X

- 예시:
  ```
  Feat: 소셜 로그인 구현
  ```

- Body/Footer: 선택 사항 (무엇을/왜 변경했는지 필요 시 작성)

---

# PR 규칙
- **대상 브랜치**: 기본적으로 `feature/* → develop → deploy`
- **PR 제목**: 간단하고 명확하게 (예: `Feat: 로그인 기능 추가`)
- **설명**: 변경 내용 / 테스트 방법 / 관련 이슈 번호(`#123`)
- **머지 조건**:
  - 최소 1명 리뷰 승인
- **머지 방식**: Squash Merge 권장 (히스토리 깔끔)
