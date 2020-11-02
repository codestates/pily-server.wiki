
<h1> 어떤 일을 하였나요?  </h1>
토글 클릭!
<br>
<br>
<details>
<summary>강한결</summary>
<ul>
<br>
<a href=https://github.com/hankyeolk><img src=https://img.shields.io/badge/Github-hankyeolk-181717?style=for-the-badge&logo=GitHub/></a>
  <li>Position: Front End</li>
  <li>Stack: </li>
  <li><span>Contributions</span>
    <ul>
      <li>
    <strong>Basic</strong>
    <ul>
      <li>A</li>
    </li>
    </ul>
<ul>
<li>
    <strong>Client Side</strong>
    <ul>
      <li>A</li>
      <li>B</li>
      <li>C</li>
    </ul>
  </li>
</ul>
</details>
<br>
<details>
<summary>최서우</summary>
<ul>
<br>
<a href=https://github.com/Seow-dev><img src=https://img.shields.io/badge/Github-Seowdev-181717?style=for-the-badge&logo=GitHub/></a>
  <li>Position: Front End</li>
  <li>Stack: TypeScript, React Hooks, React-Quill, Styled-Component, Ant-Design, Multer </li>
  <li><span>Contributions</span>
    <ul>
      <li>
    <strong>Basic</strong>
    <ul>
      <li>A</li>
      </li>
    </ul>
<ul>
<li>
    <strong>Client Side</strong>
    <ul>
      <li>A</li>
      <li>B</li>
      <li>C</li>
    </ul>
  </li>
</ul>
</details>
<br>
<details>
<summary>윤정기</summary>
<ul>
<br>
<a href=https://github.com/jeff-KOR><img src=https://img.shields.io/badge/Github-JEFF--KOR-181717?style=for-the-badge&logo=GitHub/></a>
  <li>Position: Back End</li>
  <li>Stack: </li>
  <li><span>Contributions</span>
    <ul>
      <li>
    <strong>Basic</strong>
    <ul>
      <li>A</li>
      </li>
    </ul>
  </li>
      <ul>
      <li>
    <strong>Server Side</strong>
    <ul>
      <li>A</li>
      <li>B</li>
      <li>C</li>
     </li>
    </ul>
</ul>
</details>
<br>
<details>
<summary>황대성</summary>
  <br/>
  <a href=https://github.com/pig-cola><img src=https://img.shields.io/badge/Github-pig--cola-181717?style=for-the-badge&logo=GitHub/></a>

* Position: Back End

* Stack: **`Typescript`**,  **`Express`**,  **`PassPort`**,  **`Sequelize`**,  **`Multer`**,  **`Sharp`**,  **`AWS-SDK`**,  **`MySQL`** 

* Contributions
<ul>
<details>
<summary>TypeScript</summary>

- TypeScript로 sequelize구현 및 각 모델에 대하여
동적 타입 지정
- express내부에서 자주 사용되는 여러 type, interface를 helper.ts에 생성
</details>

<details>
<summary>sequelize</summary>

- database schema구성
- sequelize associate를 통한
관계구성
- migration파일 관리(ts)
</details>

<details>
<summary>passport</summary>

- sign-in, sign-out, sign-up 구현
- user정보 변화 감지후 실시간으로 session객체에 반영하여 각 API가 권한 검증 및 유저를 특정하기 용이하도록 구성함.
</details>

<details>
<summary>multer</summary>

- multer를 사용하여 FormData 처리(Image).
- AWS-SDK와 함께 사용하여 Image를 S3에 업로드.
</details>

<details>
<summary>Sharp</summary>

- 프로필 사진과 같이 큰 사이즈가 필요 없는 경우 multer와 함께 sharp를 활용하여 resize시킴.
</details>

<details>
<summary>express</summary>

- 환경에 따라 각기 다른 설정(쿠키, cors 등등) 구성.
- passport에서 저장된 session객체를 사용하기 용이하도록
assertion을 통한 객체접근 구성.
- 각 api에서 사용되는 페이지네이션 구현
- feed, magazine 등에서 api 기준에 따른 검색 기능 구현.
</details>

<details>
<summary>AWS</summary>

- image upload를 위한 버켓과 client를 위한 버켓을 분리하여 구성.
- Cloud Front를 통한 S3의 CND 처리
- RDS구성 및 설정
- EC2에서 server구동
- Elastic Load Balancing을 통하여 EC2에서 구동중인 서버와 연결
- Route 53을 통하여 client와, api server모두 https 규격으로 구성
- client는 기본도메인, api-server는 sub도메인에 연결
</details>

<br/>

<details>
<summary>작업한 API</summary>

<ul>

<details>
<summary>sign</summary>

passport를 활용하여 구현

- sign-in (로그인)
- sign-out (로그아웃)
- sign-up (회원가입)
</details>

<details>
<summary>profile</summary>

- change-profile-image (유저 이미지 변경)
- change-username (유저 닉네임 변경)
- get profile (타 유저 정보, 구독여부 조회)
</details>

<details>
<summary>Feed</summary>

- feed/create (피드생성)
- feed/myfeed (내 피드 조회, 문자 및 작성 날짜(월별)등으로 검색 기능 구현)
- feed/img-upload (feed에 삽입된 이미지 업로드)
</details>

<details>
<summary>Subscribe</summary>

- getSubscribeInfo (내가 구독중인 유저들의 목록 및 정보 조회)
</details>

<details>
<summary>Magazine</summary>

- magazine/create (매거진 생성. 타 유저가 생성한 feed가 들어올 수 없도록 2차 검증)
- magazine/getMagazine (전체 매거진 조회, 페이지네이션 구현, 문자 및 작성 날짜(월별)등으로 검색 기능 구현)
- magazine/myMagazine (내 매거진 조회, 페이지네이션 구현)
- magazine/detail (매거진 상세정보, 매거진 좋아요 여부 및 작성자에 대한 구독 여부 조회)
- magazine/img-upload (thumbnail 이미지 업로드)
</details>

<details>
<summary>Like</summary>

- like/magazine-info (유저가 좋아요 한 매거진들 조회, 페이지네이션 구현)
</details>

</ul>

</details>

</ul>
</details>