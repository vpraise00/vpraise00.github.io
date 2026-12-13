# 2026-12-13 원문 검토 기록 (미승인)

발행 승인 목록과 분리한 중간 기록. 후보 ID 2612.02556, 2612.04352, 2612.06252는 현재 승인 목록에 없음. 원본 그림 확보 및 전체 검증 전에는 발행하지 않는다.

## Praxis-1 (2612.04352v1)
원문: https://arxiv.org/pdf/2612.04352 (47쪽). §2, Figure 1, §7.2 Figure 9, Appendix A–D 일부 대조.
- Figure 1 (PDF 5쪽): 영상 encoder 14개 블록, decoder 6개 블록, action expert 16개 층. 영상과 행동을 공동 생성하되 영상 백본에 행동/pose 토큰을 직접 입력하지 않는다. expert는 encoder의 0,2,4,6,7,9,11,13번 블록을 읽는다. 행동 손실은 이 경로를 통해 백본에도 전달된다.
- §2.2: 과거 clean chunk와 현재 noisy chunk를 이용한 causal 학습. 실제 배포에서는 로봇이 관측한 영상으로 history를 갱신한다. 기록된 시연을 조건으로 쓰는 offline 평가는 폐루프 분포 이동을 측정하지 못한다.
- §7: DROID held-out window 32개, 두 번째~네 번째 chunk, 1.6초 말단 위치 오차: 실제 미래 1.14cm, 생성 미래 5.71cm. 이 차이는 성공률이 아니며 시연과 다른 유효 행동도 오차로 계산될 수 있다.
- Figure 9: 20B dense 선행 모델, 21개 정책, 각각 15k step fine-tune, 93개 window-chunk 쌍. 일반 영상 10시간→100k시간에서 oracle 오차 7.49→3.69cm. 생성 미래로 인한 추가 오차는 줄지 않음. 출시 모델 자체의 scaling 실험과 구분해야 한다.
- Appendix Table 13: 출시 백본 26.89B/활성 2.82B, 사전학습 데이터 출처와 구성은 비공개. Appendix C: flange 좌표 변환 검증 필요.
- 재현 제안: 동일 DROID window와 seed로 oracle/deployment 비교, chunk별 오차와 폐루프 성공률 별도 기록. 좌표계 및 gripper convention 검증 후 denoising step 비교. 원본 Figure 확보 및 전체 표 대조는 미완료.

## Agentic Data Curation (2612.06252v2)
원문: https://arxiv.org/pdf/2612.06252 (16쪽). 이전 v1 HTML 대신 v2 PDF 접근 성공. Figure 1과 서론 확인. teacher가 특권 상태를 읽어 시연을 생성하고 student는 센서 관측만 사용한다. 코딩 에이전트가 GaP 프로그램과 데이터 및 학습 설정을 반복 수정하되 학습 알고리즘은 유지한다. 관측 가능성, 행동 일관성, 작은 오차에 대한 강건성이 핵심 분석 축이다. v2 초록의 98.0%는 11개 단일 과제 평균, 공개 데이터/설정 비교 39.7%는 해당 자료가 있는 9개 과제 기준이므로 직접 차감하지 않는다. v1 기록의 수치를 그대로 재사용하지 말 것. 재현 제안: 동일 scene split, 데이터 수, 정책 구조 및 학습 예산을 고정하고 teacher 성공률과 student 성공률을 별도 측정. 전체 표·부록 및 그림 확보 미완료.

## SageVLA-D0 (2612.02556)
https://arxiv.org/html/2612.02556v2 및 https://arxiv.org/pdf/2612.02556 접근 실패. 기존 기록은 재검증 전 인용 금지.

상태: 미승인 3편, 신규 게시 0편. 이 파일은 연구 중간 기록이며 게시물이 아니다.
