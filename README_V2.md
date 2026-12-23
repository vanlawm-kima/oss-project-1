
# OSS Project 2 – Vertical Shooter V2

## 1. 프로젝트 소개

Python과 Pygame을 이용하여 구현한 종스크롤 슈팅 게임입니다.
OSS Project 1의 기존 기능을 기반으로 다른 개발자와 협업하여
새로운 기능을 추가하고 코드 리뷰 및 병합 과정을 진행했습니다.

## 2. 협업 정보

- GitHub ID: vanlawm-kima
- 협업자: aungmayzin494-ctrl
- 협업 방식: Issue, Fork, Branch, Pull Request, Code Review, Merge

## 3. 내 저장소 관리 (Maintainer)

| 기능 | Issue | Pull Request | 상태 |
|---|---|---|---|
| B 키 폭탄 기능 | #5 | #6 | Merged |
| 스페이스 키 연속 발사 | #7 | #8 | Merged |

### B 키 폭탄 기능

- B 키를 누르면 화면의 적 제거
- 한 판에 최대 3회 사용 가능
- 남은 사용 횟수를 화면에 표시
- 게임 재시작 시 사용 횟수 초기화
- START_BOMBS 상수를 이용한 초기값 관리

### 연속 발사 기능

- 스페이스바를 누르고 있으면 연속 발사
- 키를 놓으면 연속 발사 중단
- FIRE_INTERVAL 상수를 이용한 발사 간격 관리

## 4. 외부 저장소 기여 (Contributor)

- 기여 저장소:
  https://github.com/aungmayzin494-ctrl/pygame-shooter

| 기능 | Issue | Pull Request | 상태 |
|---|---|---|---|
| 난이도 선택 | #9 | [PR #11](https://github.com/aungmayzin494-ctrl/pygame-shooter/pull/11) | Merged |
| 연속 발사 | #10 | [PR #12](https://github.com/aungmayzin494-ctrl/pygame-shooter/pull/12) | 병합 대기 |

### 난이도 선택 기능

| 난이도 | 적 이동 속도 | 생성 간격 |
|---|---|---|
| Easy | 1–2 | 1000ms |
| Normal | 2–4 | 700ms |
| Hard | 4–6 | 400ms |

- 시작 화면에서 방향키로 난이도 선택
- 난이도별 적 이동 속도 및 생성 간격 적용
- 기존 일시정지 기능 유지

### 연속 발사 기능

- 스페이스바를 누르고 있을 때 연속 발사
- 발사 간격 및 키 입력 상태 관리
- 기존 난이도 선택 및 일시정지 기능 유지
- 코드 리뷰 반영 및 병합 충돌 해결

## 5. 코드 리뷰 및 협업 과정

- 상대방의 Pull Request 검토
- 상수 사용 및 조작 안내 개선 요청
- 코드 리뷰 피드백 반영 및 재검토 요청
- Git 병합 충돌 해결

## 6. 실행 방법

    pip install pygame
    python3 main.py

## 7. 향후 개선 사항

- 시작 화면의 B 키 조작 안내 문구 개선

## 8. 생성형 AI 사용

ChatGPT를 활용하여 기능 구현, 코드 분석, Git 명령어,
오류 해결, 코드 리뷰 및 문서 작성에 도움을 받았습니다.

자세한 사용 기록은 AI_USAGE.md를 참고해 주세요.

## 테스트 결과

- 게임 정상 실행 확인
- B 키 폭탄 기능 및 사용 횟수 확인
- 스페이스바 연속 발사 기능 확인
- 게임 재시작 기능 확인
- 병합 후 기존 기능과 추가 기능의 정상 작동 확인

## 향후 개선 사항

- 시작 화면의 B 키 조작 안내 문구 개선
