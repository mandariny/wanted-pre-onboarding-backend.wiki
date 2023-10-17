## Commit Message 구조
```
<type>: <subject>

<body>

<footer>
```

## Type
- feat: 새로운 기능 추가
- fix: 버그 수정
- chore: 기타 수정 사항
- docs: 문서 및 주석 수정
- refactor: 기능 변경 없는 코드 리팩터링
- test: 테스트 코드 추가 및 수정

## Subject
- 커밋에 대한 간단한 설명

## Body
- 커밋에 대한 자세한 설명
- 헤더만으로 표현 가능할 경우 생략

## Footer
- 생략 가능
- resolves: 관련 이슈 참조 `resolves: #{issue_num}`
- closes: 이슈를 참조하고 해당 이슈를 닫음 `close #{issue_num}`
