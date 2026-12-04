# 작업 일지

## 2026-12-04 · Claude 아티팩트 → GitHub 이전

**배경**: Claude 아티팩트(Desktop Todo)로 쓰던 할 일 앱을 두 사람이 모바일·PC에서 함께 쓰도록 GitHub로 옮김.

**결정**
- 호스팅: GitHub 무료 계정은 비공개 저장소로 Pages를 띄울 수 없어서, 코드는 공개 저장소 `todo-list`(Pages), 데이터는 비공개 저장소 `todo-list-data`로 분리.
- 저장: 별도 DB 없이 비공개 저장소의 `todos.json` 하나를 GitHub Contents API로 읽고 씀. 각자 토큰을 브라우저에 저장.
- 충돌: 항목마다 `updatedAt`, 삭제는 `deleted[id]` 기록(60일 보관) → 항목 단위 병합, sha 충돌(409/422) 시 다시 받아서 합친 뒤 재시도.
- 반영: 변경 후 1.2초 디바운스 저장, 20초 폴링(ETag로 변경 없으면 304) + 앱 복귀 시 즉시.

**변경 내용** (원본: `backup/artifact-original.html`)
- `window.claude` db 동기화 → GitHub 동기화로 교체, 하단 '동기화' 설정 패널 추가
- Claude 데스크톱 전용 기능(설치·항상 위·창 드래그 띠) 제거 → PWA(manifest, service worker, 아이콘)로 대체
- 모바일: 두 번 탭해서 수정, 길게 눌러 드래그(시간대·날짜 이동 포함), safe-area 여백
- 나머지 기능(탭·타임라인·카테고리·기간 일정·이월·실행 취소·백업/가져오기·단축키)은 그대로 유지

**빠진 것**: '항상 위' 고정 (일반 브라우저/PWA에서는 불가능)

## 2026-12-04 · 거의 실시간 반영
- 폴링 20초 → 3초 (화면이 보일 때만, ETag 304는 요청 한도 미차감). 이전 버전: backup/index-2026-12-04-poll20s.html

## 2026-12-04 · 실제 연결 및 검증
- fine-grained 토큰(todo-list, todo-list-data 전용, Contents R/W, 2027-03-04 만료) 연결 완료
- 실측: 상대 쓰기→화면 8.2초 이내, 앱 추가→저장소 4.5초 이내, 양방향 삭제 반영. 테스트 항목 정리 완료
- 운영 정보는 로컬 전용 '프로젝트 정보.txt'(.gitignore)에 기록
