# 쇼핑 리스트 앱

바닐라 HTML/CSS/JS 단일 파일 쇼핑 리스트 웹앱입니다. 서버 불필요, 브라우저에서 직접 열거나 로컬 HTTP 서버로 실행합니다.

## 실행 방법

```bash
# 방법 1: 파일 직접 열기
start index.html

# 방법 2: 로컬 HTTP 서버
python -m http.server 8765
# → http://localhost:8765 접속
```

## 주요 기능

| 기능 | 동작 |
|------|------|
| 아이템 추가 | 입력 후 Enter 또는 ＋ 버튼 |
| 체크 토글 | 좌측 체크박스 클릭 |
| 개별 삭제 | 우측 ✕ 버튼 클릭 |
| 완료 일괄 삭제 | 하단 "완료 항목 삭제" 버튼 |
| 필터 | 전체 / 미완료 / 완료 탭 |

## 아키텍처

- **데이터 저장**: `localStorage` (`shopping-list-v1` 키) — 새로고침 후에도 유지
- **렌더링**: `render()` 호출 시 `<ul>` 전체를 innerHTML로 재렌더링
- **이벤트**: 리스트 영역에 이벤트 위임 (`data-action="toggle"|"delete"`)
- **필터**: `filter` 변수(`all` / `active` / `checked`)로 표시 항목 제어
