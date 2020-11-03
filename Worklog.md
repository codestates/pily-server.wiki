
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
  <li>Stack: `Typescript`, `React`, `React Hook`, `kakao map api`, `Redux`, `Styled-Components`, `Antd`, `React-Spring`, `axios`</li>
  <li><span>Contributions</span>
  <ul>
    <details>
      <summary>TypeScript</summary>
        - data, props, state 타입을 interface 파일로 구분하여 작업 진행 <br/>
        - 타입스크립트 기반의 리액트 컴포넌트 구성 (tsx), 이벤트 핸들러 함수 타입 정의 <br/>
        - styled-components의 typed props를 활용하여 CSS 조건부 처리 <br/>
    </details>
    <details>
      <summary>React with Typescript</summary>

      1. 메인페이지 <br/>
      - styled-components로 매거진 목록 그리드 형태의 컴포넌트 구성 <br />
      - 카드 슬라이드 그리드 구성 <br />
      - useEffect hook, IIFE 함수로 메인페이지 랜더시 인증 정보 확인 <br/>

      2. 마이페이지 <br/> 
      - 유저 이미지 변경, 유저 닉네임 변경, 유저 닉네임 유효성 검증 처리 <br />
      - 유저가 작성한 매거진, 피드, 좋아요, 구독 유저 목록 조회 그리드 컴포넌트 구성 <br />
      - 탭 메뉴 이동에 따른 데이터 차별적으로 호출하는 hook 구축 <br />
      
      3. 피드 작성 페이지 <br />
      - 페이지 전체 컴포넌트 설계 <br />
      - 카카오 지도 api (map api)를 활용하여 위치 정보 검색, 저장, 위치 이름 커스텀 반영 <br />
      - 별점 시스템 및 피드 발행 api 구축 <br />

      4. 매거진 작성 페이지 <br />
      - 페이지 전체 컴포넌트 설계 <br />
      - react-spring 라이브러리를 이용해서 slide modal, preview modal에 대한 애니메이션 처리 <br />
      - 유저가 작성한 피드를 불러오는 api  <br />
      - 선택된 피드가 매거진 발행 컴포넌트에 반영되고 유저가 원하는 방법대로 정렬되는 그리드 시스템 구축 <br />
      - 매거진 개별 컴포넌트 생성을 위한 유틸리티 함수 설계 (generateFeed)  <br />

      5. 유저 인증 상태 관리 로직 <br />
      - react-redux의  useSelector, useDispatch 훅을 이용한 리덕스 상태 dispatch <br/>
      - 타입스크립트 기반의 리덕스 로직 구축 <br/>
      - 로그인 및 사용자 인증이 필요한 페이지에 대한 확인 처리 <br/>

      6. 서비스 전체에 대한 HTTP 요청 api 작업 및 검수 <br/>
      - 클라이언트에서 서버로 요청되는 모든 api 담당 및 최종 테스트 진행  <br/>
      - axios 라이브러리를 활용 <br/>

      7. CSS  <br/>
      - styled-components를 기반으로 서비스 전체에 반응형 디자인 반영 <br/>
      - react-spring 라이브러리를 활용하여 애니메이션 효과 처리 <br/>
      - ant design 라이브러리의 스타일링 컴포넌트 커스텀 활용 <br/>

    </details>  
  </ul> 
</details>
<br>
<details>
<summary>최서우</summary>
<ul>
<br>
<a href=https://github.com/Seow-dev><img src=https://img.shields.io/badge/Github-Seowdev-181717?style=for-the-badge&logo=GitHub/></a>

* Position: Front End

* Stack: **`Typescript`**,  **`React Hooks`**,  **`React-Quill`**,  **`Stlyed-Components`**,  **`Multer`**,  **`Ant-design`**, **`Axios`**

* Contributions
    <ul>
      <details>
      <summary> TypeScript </summary>
         - Styled-Components의 Typed Props를 활용하여 CSS 조건부 처리 <br/>
         - 타입스크립트 기반으로 리액트 컴포넌트 구성, 이벤트 핸들러 함수 타입 정의
      </details>
      <details>
      <summary> React w/ Types </summary>

        1. Modal
         1-1. Login && SignUp Page
           - useEffect를 통해 매 타이핑마다 유효성 검사를 통해 처리
           - 빈 문자열에 대해서도 유효성 검사를 처리
         1-2. Magazine Search Page
           - 데이터를 쿼리 기반으로 서버에 요청 후 메인페이지에 렌더 처리
         1-3. Preview
           - 나의 피드와 메거진 작성 페이지에서 검색된 피드들에 대해 미리보기 구현
         1-4. Floating Action Button (FAB)

        2. 피드작성 페이지
           - React-Quill Editor를 모듈화 처리하여 진행
           - Multer를 통해 base64 기반인 Image URL를 콜백 받은 후 서버에 요청

        3. Axios 기반 API 작성
           - Search Magazine API
           - Upload Image API
           - Send Feed API
           - User Nickname Validation API

        4. Style On Components
           - Styled-Components를 기반으로 반응형 디자인 반영
           - Ant design 라이브러리를 이용하여 컴포넌트들을 커스텀화
    </ul>
</details>
<br>
<details>
<summary>윤정기</summary>
<ul>
<br>
<a href=https://github.com/jeff-KOR><img src=https://img.shields.io/badge/Github-JEFF--KOR-181717?style=for-the-badge&logo=GitHub/></a>
  <li>Position: Back End</li>
  <li>Stack: Typescript, node.js, express</li>
  <li><span>Contributions</span>
    <ul>
      <li>
    <strong>Basic</strong>
    <ul>
      <li>DB 스키마 설계</li>
      <li>MVC 패턴 구조 작성</li>
      </li>
    </ul>
  </li>
      <ul>
      <li>
    <strong>Server Side</strong>
    <ul>
      <li>Sequelize를 이용한 API 작성</li>
      <li>로그인 유효성 검사 구현</li>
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