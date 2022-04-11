# GDG
***Gijol Development Guide - FrontEnd***

***지졸 개발 가이드***

Last modified date : Apr 11, 2022

# Gijol Commit Convention
### Commit types

- feat : 새로운 기능에 대한 커밋
- fix : 버그 수정에 대한 커밋
- build : 빌드 관련 파일 수정에 대한 커밋
- design : UI 수정에 대한 커밋
- refactor : 코드 리팩토링에 대한 커밋

- ci : CI 설정 수정에 대한 커밋
- test : 테스트 코드 수정에 대한 커밋

- docs : 문서 수정에 대한 커밋
- chore : 그 외 자잘한 수정에 대한 커밋

### Commit message 7 rules

1. 제목과 본문을 빈 행으로 구분한다
2. 제목을 50글자 내로 제한
3. 제목 첫 글자는 대문자로 작성
4. 제목 끝에 마침표 넣지 않기
5. 제목은 명령문으로 사용하며 과거형을 사용하지 않는다
6. 본문의 각 행은 72글자 내로 제한
7. 어떻게 보다는 무엇과 왜를 설명한다

# Developing Process

### Git Process

1. g**it pull master branch**
2. git checkout -b {Name of Branch}
3. Coding ...
4. git push
5. pr → merge
6. git checkout master
7. git pull 
8. git branch -D {Name of Branch}

# Gijol Frontend

### Project Info

- React<Typescript>
- eslint(es6) → airbnb

### Project Structure

- src
    - assets (img)
    - components (page에 들어가는 요소들)
    - pages
    - common (Footer,Header)

root 경로 : src

```tsx
//components에 있는 example.tsx
import Example from 'components/example';
```

- How to deploy
```tsx
// npm run deploy
```