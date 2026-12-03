# 1분 만에 끝나는 내게 맞는 AI 비서 찾기 테스트

모바일 퍼스트 단일 `index.html` 정적 웹앱 (서버·DB 없음).

- 5문항 카드형 UI + 진행률 바, 이전 질문으로 돌아가기
- 결과 4유형: A 일상·실행(피클) / B 리서치·정리(Meta Muse) / C 무료 투트랙(피클+Muse) / D PC 빌더(Claude Pro + Aside)
- 초대코드 원클릭 복사, 결과 공유(Web Share API, 미지원 시 복사)·텍스트 복사
- `#r=A`~`#r=D` 링크로 결과 화면 바로 열기
- 모든 결과 하단 Threads 팔로우 버튼

## 수정
- 질문·배점: `QUESTIONS` (Q1 배점 3점, 동점이면 Q1 선택 유형 우선)
- 결과 문구·조합: `RESULTS`, 링크·초대코드: `SVC`

## 배포
`main` 푸시 → GitHub Actions(`.github/workflows/pages.yml`)가 GitHub Pages로 자동 배포.
