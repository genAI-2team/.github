<img width="210" height="36" alt="logo" src="https://github.com/user-attachments/assets/dc05e48a-a3f7-40d3-b228-3d6bb51d386a" />

> Spring AI 1팀 겹겹 · Gen AI 기반 Backend 개발자 양성과정 최종 프로젝트

# 프로젝트 개요
내 동선의 날씨를 보고, 옷장에서 오늘 입을 옷을 골라주는 AI 옷차림 추천 서비스

집과 주 활동 장소를 등록하면, 그 이동 동선의 날씨를 기준으로 AI가 내 옷장 속 옷으로 조합을 추천합니다.
패션보다 **실용성**, 즉 덥지도 춥지도 않게 입는 것에 초점을 맞췄습니다.

## 기획 배경
- 같은 기온에도 느끼는 추위는 사람마다 다릅니다.
- 날씨 앱은 기온을 알려 줄 뿐, 내 옷장에 있는 옷으로 무엇을 입어야 할지는 알려 주지 않습니다.
- 기존 AI는 지난번에 추웠다는 내 기록을 기억하지 못합니다.

mAILOOK은 하루 동선의 날씨, 내 옷장, 입어 본 뒤의 피드백을 한곳에 모아 다음 추천에 반영합니다.

## 주요 기능
- **동선 기반 날씨 분석**: 집과 활동 장소의 날씨를 함께 보고 하루 동안의 기온 변화를 반영합니다.
- **개인화 추천**: 체질(추위·더위 민감도)과 바람·습도·햇볕 민감도에 따라 같은 날씨에도 다르게 추천합니다.
- **피드백 학습**: 착용 후 남긴 피드백을 그날 실제 날씨와 비교해 체질 수치에 반영합니다. AI는 메모에서 패턴을 찾아 정리합니다.
- **근거 있는 보온력 판단**: ISO 9920·ASHRAE 55 기반의 clo 수치를 RAG로 연결했습니다. LLM이 옷의 보온력을 임의로 추정하지 않습니다.
- **옷장 관리**: 같은 옷 여러 벌을 벌마다 다른 보관 위치로 관리합니다. 보관 중인 옷은 추천에서 제외합니다.
- **착용 기록**: AI 추천을 따르지 않고 직접 입은 옷과 내의 착용 여부도 기록할 수 있습니다.
- **핏 확인하기 (베타)**: 전신 사진에 추천 조합을 입힌 이미지를 생성합니다.

## 서비스 흐름
가입 → 추천 → 착용 기록 → 피드백 → 다음 날 추천

| 단계 | 내용 |
|------|------|
| 회원가입 · 장소 등록 | 계정을 만들고 집과 활동 장소, 요일과 시간으로 하루 동선을 등록합니다. |
| 옷 등록 | 사진 한 장으로 종류·소재·보온력을 채우고, 사용자가 확인한 뒤 저장합니다. |
| 오늘의 옷차림 | 동선의 시점별 체감온도에 맞춘 코디와 챙겨 갈 것을 추천합니다. |
| 착용 기록 · 피드백 | 입은 옷을 기록하고, 추웠는지·더웠는지와 영향받은 부위를 남깁니다. |
| 체질 보정 · 다음 날 추천 | 피드백이 쌓이면 보정값과 성향 문장을 정리하고, 다음 날 추천을 미리 만들어 둡니다. |

<img width="2487" height="966" alt="flow" src="https://github.com/user-attachments/assets/6c66bafc-d310-406f-82a7-9a031cf025ec" />


## 화면

| 오늘의 옷차림 | 옷 등록 (AI 분류) |
|------|------|
| <img width="1184" height="1194" alt="1  홈 화면" src="https://github.com/user-attachments/assets/3ff74a80-f8d6-48dc-a6d6-974e4199516b" /> | <img width="1184" height="1472" alt="2-1  의류 등록" src="https://github.com/user-attachments/assets/27d08153-09cf-41cc-8155-4f6d61b0b214" /> |

| 피드백 | 내 설정 (체질) |
|------|------|
| <img width="1184" height="1408" alt="7  피드백 화면" src="https://github.com/user-attachments/assets/60f28253-7995-4453-9f7c-c1f7289f41d4" /> | <img width="1184" height="1587" alt="3  내 성향" src="https://github.com/user-attachments/assets/c229e34c-26ee-4812-b04a-5f9795212d39" /> |

| 장소 · 일정 | 핏 확인 |
|------|------|
| <img width="1184" height="1049" alt="2  동선 수정 및 추가" src="https://github.com/user-attachments/assets/144bc3f2-e040-4f3e-b87f-4d5fb0f5107c" /> | <img width="1199" height="911" alt="1  조합미리보기" src="https://github.com/user-attachments/assets/55c549b4-bec3-4d4e-85ca-2bea8be53652" /> |

## 개발 기간
- 2026.11~2026.12(4주간)

## 개발 인원
- 총 4인 · 전원 풀스택

## 팀원 소개
| 이름 | 담당 |
|------|------|
| 정동화 | 프로젝트 총괄(PM), 통합 관리, 회원 및 회원 설정, 집·활동 장소(요일·시간·실내/야외), 오늘 동선, 장소 검색(카카오 지도 연동) |
| 강민주 | 홈, 옷 추천(AI), 착용 기록 |
| 전이레 | 설계 및 디자인 리드, 공통 기반, 날씨(기상청 연동·체감온도), 성향 및 피드백 저장, 성향 요약·갱신(AI), 옷 보온 관련 RAG 적용 |
| 최수인 | 옷장, 보관 위치·상태, 이미지 인식을 통한 옷 분류, AI 이미지 합성(핏 확인하기) |

## 기술 스택

### Backend
- Java 21
- Spring Boot
- Spring Security · JWT
- MyBatis
- Spring AI
- PostgreSQL · pgvector

### Frontend
- JavaScript
- React
- Next.js
- Axios
- Tailwind CSS

### AI
- OpenAI (분류 · 추천 · 착용 이미지 · 임베딩)
- RAG (pgvector 유사도 검색)

### Infra
- Cloudflare R2 (옷 사진 저장)
- GitHub Actions (PR 빌드 확인)

### External API
- 기상청 API
- KAKAO MAP API

### Collaboration
- Git
- GitHub
- Notion

## 아키텍처
<img width="2487" height="1051" alt="architecture_1" src="https://github.com/user-attachments/assets/6c39d1c2-f2e2-4c13-9edc-b396d341ff04" />

- 브라우저는 Next.js 서버(Route Handler)를 거쳐 백엔드를 호출하고, 이때 JWT를 붙여 전달합니다.
- 백엔드는 Spring Security에서 JWT를 검증한 뒤 Controller → Service → DAO → Mapper XML 순서로 처리합니다.
- AI는 서비스 계층에서만 호출합니다. AI는 판단만 하고, 검증과 저장은 코드가 맡습니다.
- 보온 기준표 111건을 임베딩해 pgvector에 저장하고, 옷을 등록할 때 가까운 근거를 찾아 보온값에 반영합니다.

## ERD
<img width="2487" height="967" alt="erd_1" src="https://github.com/user-attachments/assets/71a44c25-65d6-44b1-9b4e-3293a6722a44" />
<img width="2487" height="972" alt="erd-user-place-preference_1" src="https://github.com/user-attachments/assets/6bb1c1d7-154b-4038-9d6f-036b9af1c99d" />
<img width="2487" height="607" alt="erd-closet_1" src="https://github.com/user-attachments/assets/2f3af533-0e07-4e17-bf41-d45a6643d845" />
<img width="2199" height="1042" alt="erd-wear-recommendation_1" src="https://github.com/user-attachments/assets/752f874d-7882-40a5-a018-ada616b12263" />
<img width="2487" height="970" alt="erd-weather-feedback_1" src="https://github.com/user-attachments/assets/e71f5016-0118-473a-9140-10e2f7ce9660" />


## AI 적용

| 도메인 | AI가 맡는 일 | 코드가 맡는 일 |
|------|------|------|
| 옷 분류 | 사진으로 종류·소재·계절 용도 분류, 보온 근거 선택 | 같은 분류의 근거 검색, 근거의 clo 사용 |
| 추천 | 후보 안에서 코디 선택, 추천 이유 설명 | 시점별 필요 보온력 계산, 후보 생성, 겹쳐 입기 규칙 검증 |
| 체질 | 피드백 메모를 보고 항목마다 후보 선택, 성향 문장 정리 | 보정값 후보 생성, 근거 피드백 검증, 단일 트랜잭션 반영 |
| 핏 확인 | 사람·옷 사진 확인, 착용 이미지 생성 | 사진 크기 조정, 요청 검증 |

## 개선

| 항목 | 개선 전 | 개선 후 |
|------|------|------|
| 옷 분류 입력 토큰 (평균) | 약 14,000 | 약 4,000 (약 71% 감소) |
| 옷 분류 시간 (브라우저 평균) | 7.6초 | 5.3초 (약 30% 단축) |
| 같은 사진에서 보온값이 일정한 옷 | 35% | 100% (RAG 적용) |
| 표준 clo 일치율 | 48% | 100% (RAG 적용) |
| 착용 이미지 생성 시간 | 24.1초 | 14.3초 (약 40% 단축) |
| 전신 사진 크기 | 5.5MB | 107KB |
| 다음 날 아침 추천 대기 시간 | 평균 18.7초 | 0.3초 이내 (전날 미리 생성) |

개발 중 여러 실험까지 모두 진행했는데도 AI 사용 비용은 총 14.45달러였습니다.

그 밖에 해결한 문제
- 양말·신발·액세서리의 보온력이 과소 표시되는 문제
- 추운 날 여름용 의류가 추천되는 문제
- 사람이 아닌 사진에도 착용 이미지가 생성되는 문제
