## Time Rule
시간  | 일정
----- | -----
09:00 | Stand-Up 미팅
10:00 | Dev
12:00 | 점심 시간
13:00 | Dev
18:00 | 저녁 시간
21:00 | 코드 리뷰
21:30 | Dev

- 휴식 규칙
  - 50분 코딩, 10분 휴식
  - 점심 시간: 12:00 - 13:00
  - 저녁 시간: 18:00 - 21:00
  - 주말(토, 일) 13:00 - 21:00

***

## Version Rule
- Node (v16.14.2)
- NPM (8.5.0)

***

## Commit Message
- git add . 사용을 금지합니다. 반드시 git add 파일명, commit 메시지 세분화를 부탁 드립니다.

```
추가: 내용?
수정: 내용?
삭제: 내용?
```

***

## Lint Rule
- var는 사용하지 않습니다.
- 변수명은 camelCase를 사용합니다. ex) adminLogin
- 파일명은 PascalCase를 사용합니다. ex) AdminLogout

- ESLint
```
module.exports = {
  env: {
    browser: true,
    es6: true,
    node: true,
  },
  extends:['airbnb','prettier/react', 'eslint:recommended','plugin:prettier/recommended'],
  rules:{
    'react/jsx-filename-extension': 
    ['error', { 'extensions': [".js", ".jsx"] }],
  }
};
```

- Prettier
```
module.exports = {
  singleQuote: true,
  semi: true,
  useTabs: true,
  tabWidth: 2,
  trailingComma: 'all',
  printWidth: 80,
  arrowParens: 'always',
};
```

📂 File Structure (나중에..)
```
.
├── signup
|   ├── index.js
|   ├── signup.js
|   └── signup.test.js
├── profile
|   ├── index.js
|   ├── profile.js
|   └── profile.test.js
```

***

## Branch Name Rule
main: 가장 최신 배포된 버전 (main 절대 push 금지) <br/>
hotfix: main에 병합 <br/>
dev: Release 계획에 따라 main 전 단계 <br/>
feature: dev에 merge, naming? -> feature/이슈번호-이름 ex) feature/1-branch-name <br/>

![BNF](https://user-images.githubusercontent.com/75208878/161593376-da9b36bb-2c0d-48e6-8f43-6da528bbcad6.jpeg)

***

## Pull Request Rule <br/>
* Pull Request Time: 17:50 <br/>

* 줄바꿈과 같은 사소한 변경사항도 반드리 리뷰를 체크하고, comment를 작성합니다. <br/>

* 작업 중, PR 필요한 경우 팀원에게 리뷰 요청을 부탁 드립니다. <br/>

* PR 작성 예시
```
[Client] / feature/1-branch-name to hotfix / 수정: 55번 줄 부터 57번 줄
```

```
[Server] / feature/2-branch-name to hotfix / 수정: 로그인 함수 수정
```


