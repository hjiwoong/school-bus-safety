# 통학이 — AI 통학버스 미하차 교차검증 · 안전관리 서비스

통학버스 기사가 승차 완료와 종점 하차 때 차량 내부 사진을 찍어 올리면, 서버가 YOLO로 인원을 세어 승차 인원과 비교하고 미하차(차 안에 남은 아이) 의심을 판정합니다. 의심되면 기사·관리자·보호자에게 알림을 보내고, 기사가 차량 내부를 직접 확인하고 사유를 남겨야 운행을 종료할 수 있습니다.

> AI 판정은 기사의 하차 확인 의무를 대신하지 않는 보조 수단입니다.

<p align="center"><img src="docs/images/architecture.jpg" width="900" alt="시스템 아키텍처"></p>

## 저장소 구조

| 폴더 | 내용 | 기술 |
|---|---|---|
| [`api/`](api/) | API 서버, 관리자 웹(`/admin/`), YOLO 인원 판정, AI 챗봇(RAG) | Python · FastAPI · YOLO |
| [`app/`](app/) | 기사 앱 / 학부모 앱 (로그인한 계정의 역할에 따라 화면 분리) | Flutter |

각 폴더의 README에 기능, 실행 방법, 결과가 자세히 정리되어 있습니다.

- 서버 → [api/README.md](api/README.md)
- 앱 → [app/README.md](app/README.md)

## 팀원과 역할

| 이름 | 역할 | 담당 |
|---|---|---|
| 전지웅 | 팀장 · 서버 · DB · AI | FastAPI 서버, MySQL DB, JWT 인증, 운행·사진·경고 API, SSE·FCM 알림, YOLO 모델 학습(K1~K5), LLM 요약·Agent·RAG·챗봇, 앱·웹 최종 통합, 통합 테스트, 배포 |
| 김지수 | 기사 앱 · AI 데이터 | 기사 Flutter 앱(운행 시작, 탑승 지도, 승차·종점 촬영, 판정·운행 종료, 운행 기록), 버스 배정, 데이터 라벨링 |
| 김태환 | DB · 관리자 웹 | 관리자 웹 전체 화면(대시보드, 실시간 경고 처리, 학생·보호자·버스 관리), 노션 문서 관리 |
| 김민지 | 학부모 앱 · AI 데이터 | 학부모 Flutter 앱(홈, 출결, 알림, 경고 상세, AI 채팅), 데이터 생성·라벨링, AI 성능 평가, 발표 자료 |

### 전지웅 주요 작업

- AI 생성 이미지로 학습한 모델이 실제 사진에서 재현율 0.18에 그쳐, 직접 촬영한 사진 216장으로 데이터를 다시 만들고 YOLO26s를 전이학습 (K1~K5 비교, 정확 일치율 75.8% → 83.3%)
- 확실한 검출은 '미하차 의심', 애매한 검출은 '확인 필요'로 나누는 2단계 판정 규칙 설계
- 경고 등급은 코드 규칙이 정하고 LLM은 안내 문장만 쓰도록 역할 분리, 인원 수는 서버가 고정해 LLM이 바꾸지 못하게 처리
- 법령·매뉴얼 PDF를 조문 단위로 임베딩한 RAG(출처·쪽 번호 표시)와 대화형 챗봇
- 학부모 앱 홈 화면을 자주 쓰는 기능 위주로 한눈에 보이게 UX/UI 전면 수정
- 저장소·브랜치 관리, 팀원 PR 30여 건 리뷰 및 병합

## 시연 영상

[![통학이 시연 영상](https://img.youtube.com/vi/SwHj1bBDsP4/hqdefault.jpg)](https://youtu.be/SwHj1bBDsP4)

승차 촬영부터 종점 촬영, 잔류 인원 경고, 학부모 알림까지 실제 휴대폰으로 시연한 영상입니다.

## 주요 화면

#### 기사 앱

| 운행 시작 | 탑승 지도 | 정상 판정 |
|:---:|:---:|:---:|
| <img src="docs/images/driver-home.jpg" width="200" alt="운행 시작"> | <img src="docs/images/driver-boarding-map.jpg" width="200" alt="탑승 지도"> | <img src="docs/images/driver-result-normal.jpg" width="200" alt="정상 판정"> |

| 미하차 의심 | 사유 입력 후 종료 | 안전 확인 안내 |
|:---:|:---:|:---:|
| <img src="docs/images/driver-result-suspect.jpg" width="200" alt="미하차 의심"> | <img src="docs/images/driver-end-reason.jpg" width="200" alt="사유 입력 후 종료"> | <img src="docs/images/driver-alert-guide.jpg" width="200" alt="안전 확인 안내"> |

#### 학부모 앱

| 홈 | 버스 운행 현황 | 알림 |
|:---:|:---:|:---:|
| <img src="docs/images/parent-home.jpg" width="200" alt="홈"> | <img src="docs/images/parent-bus-status.jpg" width="200" alt="버스 운행 현황"> | <img src="docs/images/parent-alerts.jpg" width="200" alt="알림"> |

| 결석 신청 | AI 챗봇 |
|:---:|:---:|
| <img src="docs/images/parent-absence.jpg" width="200" alt="결석 신청"> | <img src="docs/images/parent-chatbot.jpg" width="200" alt="AI 챗봇"> |

#### 관리자 웹

| 대시보드 | 경고 관리 |
|:---:|:---:|
| <img src="docs/images/admin-dashboard.jpg" width="420" alt="대시보드"> | <img src="docs/images/admin-alerts.jpg" width="420" alt="경고 관리"> |
| **경고 상세·조치 이력** | **운행 상세** |
| <img src="docs/images/admin-alert-detail.jpg" width="420" alt="경고 상세"> | <img src="docs/images/admin-trip-detail.jpg" width="420" alt="운행 상세"> |

## 촬영 방식

| 휴대폰 거치대 (헤드레스트 고정) | 촬영 각도 |
|:---:|:---:|
| <img src="docs/images/camera-mount.jpg" width="400" alt="휴대폰 거치대"> | <img src="docs/images/shooting-angle.jpg" width="400" alt="촬영 각도"> |

운전석·조수석 헤드레스트에 고정한 휴대폰이 30~40° 아래로 2·3·4열을 내려다보며, 탑승 완료와 종점 하차 때 두 번 촬영합니다.

## 서비스 흐름

<p align="center"><img src="docs/images/service-flow.jpg" width="900" alt="서비스 흐름도"></p>

## 결과 요약

| 항목 | 목표 | 결과 |
|---|---|---|
| 인원 카운트 정확도 (±1명 이내) | 80% 이상 | 98.5% |
| 미하차 감지 정확도 | 90% 이상 | 90.7% |
| 사진 업로드 → 알림 지연 | 평균 5초 이내 | 4.78초 |
| 기능 테스트 | - | 44개 항목 통과 |

## 산출물

| 문서 | 내용 |
|---|---|
| [AI 설계서](docs/산출물/AI_설계서.pdf) | 데이터셋 구성, AI 생성 이미지에서 실제 촬영 사진으로 바꾼 이유, YOLO 학습 과정(k1~k5), 승차·종점 교차검증 로직, Agent 판단 기준, LLM 요약·RAG·챗봇 설계 |
| [AI 성능 평가 보고서](docs/산출물/AI_성능_평가_보고서.pdf) | Test 66장 평가 결과와 KPI, 실제 인원과 예측 인원 비교, 모델별·상황별 결과, 실패 사례 분석, 신뢰도 기준 선택, 한계와 개선 방향 |
| [기술 검증 기록 (PoC)](docs/산출물/기술_검증_기록_PoC.pdf) | 본 개발 전·중간에 작게 확인한 11건: 기본 YOLO와 AI 생성 이미지 학습의 실패, 블루투스 카메라 대신 휴대폰 촬영, 두 단계 판정, 신뢰도 기준, Gemini 장애 대비, 알림 지연 측정, 검증 후 범위에서 뺀 것 |
| [개인정보 처리 방안](docs/산출물/개인정보_처리_방안.pdf) | 수집 정보와 보관 방법, 아동 사진 처리(두 장만 촬영, 사람 수만 셈, 14일 뒤 자동 삭제, 열람 제한), 저장·흐림 처리를 하지 않은 이유, 위험과 대응, 동의 절차, 학습 데이터의 초상권·저작권 |
| [API 명세서](docs/산출물/API_명세서.pdf) | 공통 규칙과 응답 코드, 기능별 전체 API 목록(계정·자녀 연결·결석·운행·경고·AI·관리), 로그인부터 승차·종점 사진, 운행 종료까지 핵심 API의 요청·응답 |
| [테스트 결과서](docs/산출물/테스트_결과서.pdf) | 서버 기능 44개 항목과 저장소 자동 테스트, 앱부터 관리자 웹까지 이어지는 통합 테스트(IT-01~09), 실기기 테스트, 발견한 문제와 수정, 요구사항별 테스트 연결 |

## 데이터베이스 구조

<p align="center"><img src="docs/images/erd.jpg" width="900" alt="ERD"></p>

계정·학생/보호자·버스/운행·경고/알림 4개 영역, 18개 테이블로 구성됩니다.

## 시연 환경

발표·시연 기간에는 서버 노트북에서 FastAPI(uvicorn)를 실행하고, ngrok 고정 HTTPS 주소로 외부에 공개해 앱(APK)과 관리자 웹(`/admin/`)을 연결했습니다. 비밀 키는 서버의 `.env`에만 보관했습니다. 현재는 상시 운영 중인 서버가 아니며, 실행 방법은 [api/README.md](api/README.md)에 있습니다.

## 개발 기간

2026.10.12 ~ 2026.11.30

## 이력

이 저장소는 기존 [final_project_api](https://github.com/hjiwoong/final_project_api)와 [final_project_app](https://github.com/hjiwoong/final_project_app)을 커밋 기록을 유지한 채 `git subtree`로 합친 것입니다.
