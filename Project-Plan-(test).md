## Project Idea
* 동일한 아이디어로 이미 서비스되고 있는 프로덕트가 있는가? <br/>
Yes, Inven 이라는 Game Community가 존재하고 있으며, 현재 html, css, javascript만으로 구상된 사이트입니다.


* 프로젝트에 핵심적으로 반영할 기능을 리스트업 <br/>
User가 활용할 수 있는 게시판, 앨범

* 프로젝트의 개성 또는 유사 서비스보다의 강점 <br/>
프론트 하는 분들에게 이야기 들어보기.. html, css만으로 충분히 멋진 사이트를 구성할 수 있지만, 효율적으로 유지 보수하고 주절주절..

***

## Project Plan
모든 기능을 리스트업 하세요.
(구두로 합의 하지 말고, 반드시 기능, 페이지 등 구체적으로 서술해주세요.)
(프로젝트 아이디어에 기반해 해당 기능이 왜 필요한지 목적과 함께 기술하면 좋습니다.)

ex) 잘못된 예
```
노트 작성 기능
```

ex) 올바른 예
```
사진에 노트 작성 기능: 해당 사진에 대한 기록을 짧은 글로 함께 남기기 위함
```

### Bare minimum requirements

### Advanced

### Nightmare

***

## Wireframe
miro 또는 figma를 사용해서 페이지별 기획해보기 (반드시 백엔드도 함께해야합니다.)
금일 miro 또는 figma 뭘로 할지 협의해서 정하기

***

## FlowChart (선택사항)
설문 조사 후 결정

***

## DB Schema

## etc..




***




***



🎉 Branch name: 기능별 Branch 생성
🎉 Code Convention: (추천 -> 특정 prettier 사용하기)


***


Project Schedule (Dev)
휴식 시간: 담탐 1시간에 10분씩

평일

시간	일정 내용	세부
09:00	standup	전 날 추가 작업한 부분, 그 날 할 일 공유
09:30	develop	
12:00	lunch	
13:00	meeting	오전 이슈, 팔로업
13:30	develop	
17:00	devlog	각자 issue card 작성
17:00	code review	devlog 기반 공유
18:00	dinner	
19:00	develop	

주말 (토, 일)

13:00 -- ?? 까지 진행

***

🎯 Issue Sharing Guide
도움이 필요한 경우, Discord 질문 업로드, 망설이지 말고 질문하기

❗️ Git Rule
반드시 Branch에서 작업하기

master/main push 금지, Pull request 활용하기

Pull Request 시 conflict 문제 해결하기

Merge, conflict 문제 제거 후 feature Branch 삭제하기

.gitignore 사용하기

.env 수정 시 반드시 공유

💡 Commit Message Rule
동명사X 관사X 명사O
부정문 Don't 사용
줄 바꿈을 통해서 제목과 본문을 구분
제목에 대문자를 사용
제목을 마침표 사용 X
제목에 명령법(imperative mood) 사용
오타 수정 = Fix typo

(수정 예정)

⌨️ Type Commit
Type	Description	Note
FIX	올바르지 않은 동작을 수정	
ADD	코드나 테스트, 예제, 문서 등의 추가	
REMOVE	코드의 삭제	
USE	특별히 무언가를 사용해 구현	
REFACTOR	전면 수정	
SIMPLIFY	복잡한 코드를 단순화	
UPDATE	개정이나 버전 업데이트	Fix와는 달리 Update는 잘못된 것을 바로잡는 것이 아님
IMPROVE	호환성, 테스트 커버리지, 성능, 검증 기능, 접근성 등 향상	
MAKE	기존 동작의 변경	
IMPLEMENT	코드가 추가된 정도보다 더 주목할 만한 구현체를 완성	Add에 비해 더 큰 단위의 코드 추가에 사용
REVISE	문서의 개정	
CORRECT	문법의 오류나 타입의 변경, 이름 변경	
ENSURE	무엇이 확실하게 보장받는다는 것을 명시	
PREVENT	특정한 처리를 못하게 방지	
AVOID	특정한 처리를 못하게 회피	‘Prevent’는 못하게 막지만, ‘Avoid’는 회피
MOVE	코드의 이동	
RENAME	이름 변경	
ALLOW	허용 표현	
VERIFY	검증 코드	
SET	변수 값을 변경하는 등의 작은 수정	
PASS	파라메터를 넘기는 처리	

## Module versions
NPM Version (8.5.0)
Node (16.14.2)

## Code Style
Prettier (sample)
```
{
  "tabWidth": 2,
  "endOfLine": "lf",
  "arrowParens": "avoid",
  "singleQuote": true,
  "semi": true,
  "trailingComma": "all",
  "printWidth": 80
}
```

📂 File Structure (기능별)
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