## git flow 전략
main, develop, feature, hotfix, release

- 개발 완료된 feature branch는 develop에 머지 후 삭제합니다.
- feature 브랜치 이름은 feature/이슈번호-키워드 (예 : feature/8-UIComponent-button) 형식으로 만듭니다.

<br>

## Commit Convention

- [file] 파일 이동, 삭제, 생성
- [feat] 기능 추가
- [fix] 버그 수정
- [setting] 프로젝트 설정 관련 (plist 수정시)
- [refactor] 리팩터링
- [test] 테스트 코드
- [docs] 문서 수정 (readme, gitignore 등)
- [chore] 폴더 수정 및 기타 

커밋 메세지 및 본문 내용은 필요 시 2번 개행 후 간략하게 적습니다.
```
[feat] BaseView 추가 #8

- BaseView 내 configureUI, setupView 구성
```

<br>

## Coding Convention
- SwiftLint 적용
- [StyleShareGuide](https://github.com/StyleShare/swift-style-guide)

<br>

## Code Review 규칙
- [Pn 룰](https://blog.banksalad.com/tech/banksalad-code-review-culture/)