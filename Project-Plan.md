## Project Idea
* Of the Gamer, By the Gamer, For the Gamer, 게임을 좋아하는 사람들이, 자신의 존재감과 의사 표현을 자유롭게 할 수 있는 커뮤니티

* 동일한 아이디어로 이미 서비스되고 있는 프로덕트가 있는가? <br/>
Yes, [Inven](https://www.inven.co.kr/) 이라는 Game Community가 존재하고 있으며, 현재 HTML, CSS, Javascript 만으로 구현된 사이트입니다.<br>


* 프로젝트에 핵심적으로 반영할 기능을 리스트업 <br/>
  - 회원가입: 회원 가입 페이지(모달) <br/>
  - 로그인: 로그인 페이지(모달) <br/>
  - 로그아웃: 로그아웃 버튼(모달) <br/>
  - 마이페이지: 개인 정보 조회 및 수정 <br/>
  - 게시판: 회원이 직접 글을 작성할 수 있는 공간 <br/>

* 프로젝트의 개성 또는 유사 서비스보다의 강점 <br/>
  - 부드러운 화면 전환을 통해 보다 더 나은 사용자 경험을 제공할 수 있다.
  - Virtual Dom
  - Component 단위 작성을 통해 유지보수성을 향상시킬 수 있다.

***

## Project Plan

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
```
구글로그인: OAuth2.0을 활용한 구글 로그인
```

### Advanced
```
API를 활용한 Data 불러오기
```
```
조회수에 따른 인기 게시글 정렬
```
### Nightmare
```
무한 스크롤 구현
```

***

## Wireframe
* **메인 페이지**
![gamestates-01](https://user-images.githubusercontent.com/75208878/161678984-d8486e32-ab78-4751-813c-0e6c12b8ee04.png)
* **로그인 페이지**
![gamestates-02](https://user-images.githubusercontent.com/75208878/161678992-8c8751ff-6beb-4f37-ab17-4725a6d93fdd.png)
* **마이페이지**
![gamestates-03](https://user-images.githubusercontent.com/75208878/161679001-14a325cc-0c7e-4d67-8dc2-0e7a587d1240.png)
* **회원가입 페이지**
![gamestates-04](https://user-images.githubusercontent.com/75208878/161679008-af0b2cab-8657-4915-946a-52757fe86800.png)
* **게시판 페이지**
![gamestates-05](https://user-images.githubusercontent.com/75208878/161679014-a2a229c6-fcd2-4b3e-a66e-506eb2c6e621.png)

***

## DB Schema
![screenshot-dbdiagram io-2022 04 05-16_36_13](https://user-images.githubusercontent.com/43470398/161703017-469eb71d-9da7-4c05-9ac9-7158bf019c2c.png)
***

## API
![image](https://user-images.githubusercontent.com/75208878/161685441-5ada4529-7f49-4a39-b39f-7f8758acd1fd.png)
![image](https://user-images.githubusercontent.com/75208878/161685454-71486a2b-362e-462e-b42b-792587957b21.png)
![image](https://user-images.githubusercontent.com/75208878/161685462-8d33a5a9-f666-4071-841d-5e057b5ea76a.png)
![image](https://user-images.githubusercontent.com/75208878/161685465-ca3aa78f-78d0-48c5-ba90-05a3d9448e8c.png)
![image](https://user-images.githubusercontent.com/75208878/161692384-595fa3ac-6fbd-4b10-8aed-4a92b7d93d4d.png)
![image](https://user-images.githubusercontent.com/75208878/161685480-d58e78c5-22aa-4ccf-96e5-f928d7c05fde.png)
![image](https://user-images.githubusercontent.com/75208878/161692074-97bb0362-9280-4a91-8c49-5973550e96c2.png)

***
## Architectural Diagram
![awschecklist1-1024x576](https://user-images.githubusercontent.com/75208878/161597642-34ef95ec-51f4-416f-a331-c83f3dd9fd4c.png)


***

## Deploy <br/>
- Client: S3 <br/>
- Server: EC2 <br/>
- Database: RDS <br/>

