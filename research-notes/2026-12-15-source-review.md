# 2026-12-15 원문 검증 기록 (미승인)

승인 목록 재조회 결과 아래 세 ID는 미승인 상태. 세 공식 원문 접근 성공. 전체 검증 및 원본 그림 삽입 전에는 발행하지 않는다.

## SageVLA-D0 (2612.02556v2)
https://arxiv.org/html/2612.02556v2

Table 3: cross extraction에서 동일 fine-tuning 조건으로 기존 초기화 60%, 37.55N; position-force 초기화 80%, 27.93N; 후자에서 force 입력 마스킹 13.33%, 64.82N. Table 4에서 wrench prediction 제거 시 box flipping 80→13.33%, metadata 제거 시 test-tube insertion 86.67→26.67%. Appendix C/Table 10: DexJoCo 550, DexVerse 950, Bench2Dex 5200 episodes; System 1 단독 평가이며 전체 D0 평가가 아니다. Table 5 DexJoCo 평균 66.18%, DECO 56.40%, InternVLA-A1.5 50.36%. 재현 제안: 동일 초기 상태와 센서 조건에서 힘 예측 보조 손실 및 guidance age를 독립 제거하고 성공률과 접촉력 분포를 기록.

## Praxis-1 (2612.04352v1)
https://arxiv.org/pdf/2612.04352

Appendix A.1: frozen Wan2.2 VAE, 시간 4배·공간 16×16 압축, 48 channels. 14 encoder blocks는 2×2 latent patches, 6 decoder blocks는 full grid 사용. Figure 14 SIRE는 열 +1, 행 +360, 프레임 +360²의 위치 인덱스 이동을 설명한다. 20개 FFN 중 17개가 MoE. 재현 제안: 동일 video/action chunk 및 seed로 oracle 미래 영상과 생성 미래 영상 조건을 비교하고 폐루프 결과를 별도 측정.

## Agentic Data Curation (2612.06252v2)
https://arxiv.org/pdf/2612.06252

Figure 1은 코드-데이터-정책 반복 개선 과정. 11개 단일 과제 평균 98.0%와 공개 recipe가 존재하는 9개 과제 평균 39.7%는 모집단이 다르다. Appendix A/Table 6은 13개 실험의 기본 recipe를 정리하며 변경 가능 범위를 코드, 데이터, 학습 길이, checkpoint, chunk당 실행 행동 수로 제한한다. 재현 제안: 동일 시연 수와 학습 예산에서 초기 teacher와 개선 teacher를 비교하고 독립 held-out scene을 사용한다.

## 신규 후보
Steer-S1 https://arxiv.org/abs/2612.15277 ; RoboAct-WorldVLA https://arxiv.org/abs/2612.12818 ; PyRUA-Coder https://arxiv.org/html/2612.17172v1 . 제목/초록 수준 탐색이며 발행 승인 아님.

미완료: 전체 Method/Experiments/Appendix 및 그림 파일 검증, 최종 게시물, 승인 변경, 정적 빌드와 Pages 배포 확인.
