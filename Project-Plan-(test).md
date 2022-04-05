## Project Idea
* 동일한 아이디어로 이미 서비스되고 있는 프로덕트가 있는가? <br/>
Yes, Inven 이라는 Game Community가 존재하고 있으며, 현재 html, css, javascript만으로 구상된 사이트입니다.


* 프로젝트에 핵심적으로 반영할 기능을 리스트업 <br/>
- 회원가입 <br/>
- 로그인 <br/>
- 로그아웃 <br/>
- 마이페이지 <br/>
- 게시판 <br/>

* 프로젝트의 개성 또는 유사 서비스보다의 강점 <br/>
- Virtual Dom:
- Component 단위 작성:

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
```
회원 가입: User의 행동 유도 및 Spam 메시지 발송 방지 
```
```
로그인: 기록 작성 전 최소한의 인증
```
```
로그아웃: 보안 관련 issue (사용자 정보 탈취 방지 등등..)
```
```
마이페이지: 개인 정보 수정을 위함
```
```
게시판: User가 게임 정보 공유를 위함
```

### Advanced
### Nightmare

***

## Prototype
![gamestates-01](https://user-images.githubusercontent.com/75208878/161678984-d8486e32-ab78-4751-813c-0e6c12b8ee04.png)
![gamestates-02](https://user-images.githubusercontent.com/75208878/161678992-8c8751ff-6beb-4f37-ab17-4725a6d93fdd.png)
![gamestates-03](https://user-images.githubusercontent.com/75208878/161679001-14a325cc-0c7e-4d67-8dc2-0e7a587d1240.png)
![gamestates-04](https://user-images.githubusercontent.com/75208878/161679008-af0b2cab-8657-4915-946a-52757fe86800.png)
![gamestates-05](https://user-images.githubusercontent.com/75208878/161679014-a2a229c6-fcd2-4b3e-a66e-506eb2c6e621.png)


***

## Wireframe
- figma 진행

***

## FlowChart (선택사항)
설문 조사 후 결정

***

## DB Schema
dbdiagram, Dbeaver 스키마 작성하기 (협의 후 결정)

NoSQL 또는 SQL 선택하기 (협의 후 선택 -> NoSQL 사용 시 명확한 이유 및 MongoDB를 사용할 경우 추천 툴이 아닌 별도의 Schema 작성을 해야하기 때문에 개인적으로 SQL (MySQL 희망..) -> NoSQL 사용 시 명확한 이유... 는 코드스테이츠에서 그렇게 하라고 함

***

## API
구체적으로 설명하기
ex) http://gamestates.com/login
ex) http://gamestates.com/logout

200, 404, 500 등 
status code 참고 사이트: https://blog.restcase.com/5-basic-rest-api-design-guidelines/

***
## Architectural Diagram
시스템이 전체적으로 어떤 흐름을 갖는지 보여줘야 합니다. 한눈에 전체 서비스를 설명할 수 있도록..

cloudcraft 활용하기

![awschecklist1-1024x576](https://user-images.githubusercontent.com/75208878/161597642-34ef95ec-51f4-416f-a331-c83f3dd9fd4c.png)


***

## Deploy
Client: S3
Server: EC2
Database: RDS

