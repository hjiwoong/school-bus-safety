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

## 데이터베이스 구조

<p align="center"><img src="docs/images/erd.jpg" width="900" alt="ERD"></p>

계정·학생/보호자·버스/운행·경고/알림 4개 영역, 18개 테이블로 구성됩니다.

## 개발 기간

2026.10.12 ~ 2026.11.30

## 이력

이 저장소는 기존 [final_project_api](https://github.com/hjiwoong/final_project_api)와 [final_project_app](https://github.com/hjiwoong/final_project_app)을 커밋 기록을 유지한 채 `git subtree`로 합친 것입니다.
