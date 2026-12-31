# DevOps MECE 지도 — ArgoCD는 어디에 있는가

ArgoCD GitOps 치트시트(DevOpsEngine LinkedIn 글, 2026-12-29)의 8개 항목을
DevOps 전체를 6칸으로 나눈 MECE 분류 안에 배치해 쉽게 설명하는 한국어 단일 페이지.

- 핵심 한 줄: "Git에 적힌 게 클러스터에서 돌아야 한다"
- DevOps MECE 6칸 지도 (무엇을 만들까 → 어떻게 볼까), ArgoCD가 있는 ④ 배포 칸 강조
- 보안은 별도 칸이 아니라 전 단계 내장이라는 설명
- ArgoCD 8항목을 4기능 MECE(상태 정의 / 차이 감지 / 차이 해소 / 순서와 구조)로 재배치
- 조정(reconciliation) 루프 다이어그램 — 단계 클릭 시 설명 표시
- 주의점: 잘못된 커밋 전파, App of Apps blast radius, Healthy ≠ SLO, 시크릿, prune
- 지식 계층 연계: 앤트로픽 코넬노트, Kubernetes 1.38 체크리스트, 2027 AI 전망 플레이북
- 면접 한 줄 + 자가 점검 퀴즈 5문항 (즉시 채점·해설)

원글 문장은 복사하지 않고 자기 말로 재서술했다.

## 출처

- 원글: https://lnkd.in/p/gEsGAApM (DevOpsEngine, 2026-12-29)
- Argo CD 공식 문서: https://argo-cd.readthedocs.io/
