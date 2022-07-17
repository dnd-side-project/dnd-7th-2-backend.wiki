# Git Branch

## Format

`branch-type/#issue-id`

## Rule

- 적절한 브랜치 생성
- 작업 후 해당 브랜치를 생성했던 브랜치로 PR
- 작업 완료된 브랜치는 삭제

## Branch Type

![2523FFBE-7254-4157-AC5F-5A10CC84952F](https://user-images.githubusercontent.com/49931252/179385137-bac58b94-ce9b-450d-a2aa-133b53e53b52.png)

- `main` : 기준이 되는 브랜치로 제품을 배포하는 브랜치
- `develop` : 개발 브랜치로 개발자들이 이 브랜치를 기준으로 각자 작업한 기능들을 Merge
- `feature` : 단위 기능을 개발하는 브랜치로 기능 개발이 완료되면 develop 브랜치에 Merge
- `release` : 배포를 위해 master 브랜치로 보내기 전에 먼저 QA(품질검사)를 하기위한 브랜치
- `hotfix` : master 브랜치로 배포를 했는데 버그가 생겼을 떄 긴급 수정하는 브랜치
- `bugfix`: develop 브랜치에서 버그가 발생했을 때 수정하는 브랜치

## 참고

- [https://blog.dnd.ac/types-of-git-branch/](https://blog.dnd.ac/types-of-git-branch/)

# Commit Message

## format

```bash
type: title

body(본문, 생략가능)
...
```

- 제목과 본문을 빈 행으로 구분한다
- 제목을 짧고 간결하게
- 제목 끝에 마침표 넣지 않기
- 어떻게 보다는 무엇과 왜를 설명한다

## Commit Type

- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `chore`: 의존성, 배포, 설정 파일 수정
- `docs`: 문서수정
- `test`: 테스트 수정
- `improvement`: 호환성, 테스트 커버리지, 성능, 검증 기능, 접근성 등의 향상
- `style`: 코드 포맷팅, 세미콜론 누락 등 코드 기능 자체의 변경이 없는 스타일 관련
- `refactor`: 기존 코드에 대한 리펙토링을 진행
- `revert`: 특정 커밋으로 revert
- `prune`: 코드 혹은 파일 제거
- `perf`: 성능 향상

## 참고

- [https://blog.dnd.ac/github-commitzen-template/](https://blog.dnd.ac/github-commitzen-template/)
- [https://meetup.toast.com/posts/106](https://meetup.toast.com/posts/106)