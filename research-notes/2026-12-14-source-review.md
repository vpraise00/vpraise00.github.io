# 2026-12-14 원문 재검증 (미승인)

이전 기록: [12월 13일](2026-12-13-source-review.md). 신규 발행 아님.

## SageVLA-D0
https://arxiv.org/html/2612.02556v2 접근 복구. v2 날짜 12월 8일. Figure 1은 학습 데이터, 두 시스템 및 실제 7개 설정과 시뮬레이션 3종을 보여준다. Figure 2는 98차원 행동 공간과 두 학습 단계를 포함한다. System 1은 10Hz 팔·손 계획, System 0은 40Hz 팔 보정이며 손은 기존 계획을 따른다. 의미 문맥과 시간 인덱스가 있는 팔 궤적을 함께 전달한다. 예를 들어 삽입 시 접촉력이 증가해도 힘만으로는 목표 방향을 알 수 없으므로 계획을 참조해야 한다. System 1 사전학습 후 동결하고 pose-wrench 시퀀스로 System 0을 학습하며 미래 wrench 예측은 보조 감독이다. 서론 보고 수치: 전체 85.71%, S1 단독 45.71%; 별도 4과제 guidance 비교 hybrid 87.50%, latent 73.33%, semantic 43.33%. Cross extraction의 force-enabled 초기화 비교 60→80%, 최대 접촉력 37.55→27.93N. 재현 제안: 동일 초기 상태와 힘 제한을 적용하고 guidance 종류와 보정 주파수를 독립적으로 바꾸며 성공률과 최대 힘을 함께 측정. 표 및 부록의 시행별 조건과 원본 그림 확보는 미완료.

## Praxis-1
https://arxiv.org/pdf/2612.04352 v1 47쪽 재접근 성공. 서론 및 목차 대조: 일반 영상 사전학습 이후 chunk-causal 변환, embodied video mid-training, action expert 결합, 로봇별 fine-tune. 출시 mid-trained base 토큰 구성은 인간 egocentric 약 48%, 로봇 37%, 일반 영상 14%. RoboLab-120 공식 프로토콜 555/1200 성공(46.25%). DROID oracle 1.14cm, deployment 5.71cm는 기록 영상 조건의 오프라인 오차로 실제 성공률이 아니다. 2-step joint denoising, H100 왕복 0.14–0.18초, 1.6초 행동 chunk. 재현 시 관측 스트리밍 및 RTC 유무와 GPU 조건을 분리하고 실제 폐루프 성공률을 기록한다. 전체 표 및 그림 확보 미완료.

## Agentic Data Curation
https://arxiv.org/pdf/2612.06252 오늘 접근 실패. 이전 v2 기록 유지, 신규 수치 인용 없음.

발행 승인 및 빌드 변경 없음. 원본 그림과 전체 실험·부록 검증이 완료되기 전 발행하지 않는다.
