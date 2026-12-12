# Haptic Design Lab — 웹 미리보기

동운아나텍 Haptic Design Lab 브랜딩 프로젝트의 웹 소개 페이지 **검토용 미리보기**입니다.
정식 공개 전 사내 피드백 수집을 위한 저장소이며, 아직 비공개 초안입니다.

## 구성

| 파일 | 내용 |
| --- | --- |
| `index.html` | 2단계 — Haptic Design Lab 소개 페이지 (랜딩 페이지) |
| `insert-block.html` | 1단계 — dwanatech.com `/actuator-driver` 페이지용 삽입 블록 |
| `gallery/` | 데모기 갤러리 (포트폴리오) — 작업 상태는 `gallery/README.md` 참조 |

## 상태

- 측정 수치는 실측값입니다. 지그 3종 비교(60 g · 108 g · 150 g)는 2026-10 SAC Board 실측(DW7917, 1주기 구동 후 0 유지), Before/After(31.3 ms → 9.0 ms)는 마우스 데모 전시 실측입니다.
- "같은 부품, 전혀 다른 느낌" 섹션의 지그 3종 비교 버튼은 실제로 동작합니다(순수 JS, 외부 의존성 없음).
- 슬로모션+사운드 영상 자리는 아직 비어 있습니다.

## 피드백

페이지 우측 하단 "✉ 피드백 보내기" 버튼으로 보내주세요. 어떤 섹션인지 번호와 함께 적어주시면 반영이 빨라집니다.

## 정식 공개 전 해야 할 일

- [ ] `index.html`, `insert-block.html`에서 `<!-- PREVIEW ONLY --> ... <!-- /PREVIEW ONLY -->` 블록 전부 삭제 (미리보기 배너, 피드백 버튼, noindex 메타, "(실측 전)" 라벨)
- [x] `[00] ms`, `[0.0] g` 자리값을 실측 데이터로 교체
- [ ] 슬로모션 + 사운드 영상 삽입
- [ ] 저장소를 회사 GitHub organization으로 Transfer

---
노션 "Claude Cowork > Haptic Design LAB 브랜딩" 페이지에 브랜드 체계·결정 사항이 정리되어 있습니다.
