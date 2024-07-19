# 📄 Git Convention

## Branch 정책

| 브랜치명 | 역할 | 규칙 |
| --- | --- | --- |
| main | 배포 / 주요 | 항상 배포가 정상적으로 돌아가는 상태로 유지되는 브랜치. <br/> 단일 브랜치이며 삭제하지 않는다. |
| develop | 개발 | 기능(feature)이 모이며 QA / QC를 하는 브랜치. <br/> 단일 브랜치이며 삭제하지 않는다. <br/> 문제가 없으면 main 브랜치로 배포한다. |
| feature | 기능 단위 개발 | 기능 별 개발이 진행되는 브랜치. <br/> 기능 개발이 완료되면 review 이후 develop으로 squash merge 된다. <br/> merge 된 후에 해당 feature 브랜치는 삭제된다. <br/> ex) feature/#(issue number) |
| hotfix | 긴급 이슈 처리 | 배포환경(main branch)에서 급한 이슈가 생겼을 때 생기는 브랜치. <br/> main에서 분기하며 문제를 해결 후 main, develop에 바로 merge 한다. <br/> ex) hotfix/#(issue number) |

## Branch 이름 컨벤션
- 커밋 컨벤션/#이슈번호
- ex) feature/#7

## Commit 컨벤션
| name | description |
| :---: | :---: |
| feat | 새로운 기능 추가 <br/> 이때, markup 또한 포함된다. |
| style | 코드 스타일 수정 |
| design | css 수정 |
| refactor | 코드 리팩토링 |
| fix | 버그 수정 |
| chore | 빌드 업무 수정, 패키지 매니저 수정 등 잡일 |
| docs | 개발문서 관련 (README) |
| test | 테스트 코드 추가 및 수정 |
| rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업 |
| remove | 파일 삭제 |

## Commit 메세지 포멧
- 커밋 컨벤션 : 내용
- ex) feat: drop down 기능 구현