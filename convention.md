## branch 작성 규칙
**- main**

Release(배포) 할 수 있는 브랜치 
develop 브랜치가 서비스 가능한 레벨에 도달했을때 main 브랜치에 merge

**- develop** 

개발 브랜치
개발 중 병합을 위해 사용
모든 기능이 추가되고 버그가 수정되어 배포 가능한 안정적인 사태라면 develop 브랜치를 master 브랜치에 merge(병합)

**- feature**

기능을 개발하는 브랜치
기능 개발시 사용
이후 기능 개발이 완료되었을 때 develop 브랜치에 병합
```
ex) feature/{feature_name} -> feature/article, feature/login ... 
```

## Commit message 작성 규칙 

feat : 새로운 기능 추가 
`ex) commit -m "feat: ~~기능 추가"`

fix : 오류 수정

docs : 문서 관련 수정

style : 코드의 변화하지 않는 수정 
ex) 세미콜론(;), 들여 쓰기

refactor : 코드의 리팩터링

chore : 빌드 혹은 패키지 매니저 수정사항

test : test 코드 삽입 및 수정



