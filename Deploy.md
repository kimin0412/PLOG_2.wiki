# <PLOG ver.1.0.0>

- PLOG ver.1 배포일 : **2020 .07 .30 오후 9:08**
# :notebook: PLOG ver1.0.0
## 주요 기능
### :calendar: 01 스케쥴 CRUD

- 메인 화면에서 schedule 탭으로 들어가면 일자별 스케쥴과 작성한 글 확인 가능
  - 일자별 스케쥴과 작성한 글 클릭 시 상세보기로 이동

- 스케쥴의 경우 상세보기 모달에서 일정 수정, 삭제 가능
- 하단부 일정등록 버튼 클릭 시 새로운 일정 생성 가능
<br><br><br>


### :pencil: 02 POST CRUD

- 메인 화면에서 Note 탭으로 들어가면 내가 작성한 노트와 임시저장한 노트의 리스트 확인 가능
- 노트와 임시저장 노트는 모두 CRUD 가능
- 노트 생성 시 스케쥴(일정) 과 연동 가능
  - why? 자기소개서+제출일정 과 같이 연동이 필요한 경우를 위한 기능
  - 저장 시 임시저장과 저장 모두 가능
  - 키워드(해시태그) 활용 기능 추가(임시저장 시에는 불가능)
<br><br><br>


### :speech\_balloon: 03 사용자 경험 개선

- About us 페이지
  - 처음 서비스를 이용하는 사람들을 위한 서비스 요약
  - 하단부 링크를 통해 원하는 페이지로 이동 가능
- 반응형 페이지
  - 모바일 디바이스 화면에서도 서비스 이용이 가능하도록 반응형 페이지 구현
- 첫 페이지
  - 처음 홈페이지에 입장했을 경우, 로고와 들어가기 버튼 만들어 재미를 줌?!
<br><br><br><br>

## :arrow_forward: 개발 일지

### :bulb: 00 개발 설계

- 주제 확정, 개발 환경 설정

- 와이어프레임 제작
- git team rule 결정
- 역할 분담
- DB설계(ERD)
<br><br><br>


### :heavy_check_mark: 01 스케쥴 파트

- Schedule CRUD 구현
  - calendar, picker(작은 달력)에 스케줄 표시
  - picker(작은 달력)에 노트 표시
<br><br><br>

### :heavy_check_mark: 02 POST 파트

- POST CRUD 구현
  - hashtag 추가
  - schedule 연동
  - post 내용 toast UI editor 활용

- Temp POST 구현
  - post의 임시 저장
  - 임시 저장시 hashtag, schedule 미연동

- POST 검색 구현
  - post 제목으로 검색 구현
<br><br><br>

### :heavy_check_mark: 03 account 파트

- 회원가입 구현
  - 스프링 시큐리티, Token 발급 
- 로그인 구현
- 로그아웃 구현
- 배포 과정에서 CORS에러로 배포 버전에는 미포함
- 소셜로그인의 경우, 로컬에서는 구현 성공
  - 추후 회원가입, 로그인 구현 이후 코드 합칠 예정
  - 마찬가지로 배포 버전에는 미포함
<br><br><br>


### :heavy_check_mark: 04 에디터 파트

- 오픈 소스 toast UI 활용
  - step1. vue 환경에서 화면에 띄움
    - 마크다운 형식이 html 태그 형식으로 변환된 화면을 비교 화면으로 띄움
  - step2. 에디터로 작성한 내용을 DB에 저장
    1. html 태그 형식의 스크립트를 html Entity 형식으로 변환. (html-entities API 사용해서 Encoding.)
    2. 변경된 HTML Entity를 DB에 추가.
  - step3. DB에서 다시 화면으로 컨텐츠 불러오기
    1. DB에서 HTML Entity 정보 불러오기
    2. HTML Entity를 HTML 태그로 Decoding.
<br>
<img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/wiki/image/xss.png" width="700"><br>
[참고](https://medium.com/devsoonote/markdown-api%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4%EC%84%9C-db%EC%97%90-html%EB%A1%9C-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0-2-c05583206e76)
<br><br><br>


### :heavy_check_mark: 05 Frontend(화면) 파트

- 전체 구조 잡기
  - 메인화면에서 주요 기능으로의 라우터 페이지 구현
  - 깔끔한 컨셉으로 디자인
- 세부 구조 잡기
  - 특정 라우터에서 다른 라우터 페이지로의 이동 경로 설정
  - 각 기능 별 라우터페이지 폴더 분류
- 뷰티파이 컴포넌트 활용
- 홈페이지 처음 접근 시 메인 화면에 로고만 띄우기
  - 세션 스토리지를 활용해 처음에만 로고 나오도록(새로고침 해도, 데이터를 유지시킴)

- 반응형 화면 일부 구현
  - 뷰티파이 그리드 시스템을 활용해 큰 디바이스와 작은 디바이스에서 보이는 화면을 다른 느낌으로 구현
  - 주요 차이점(네비게이션바, 컨텐츠 스타일)
  - 주요 기능과 관련된 화면 구현을 목표로 진행
<br>
<p float="left">
<img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/wiki/image/mobile1.png" width="300">
<img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/wiki/image/mobile2.png" width="300">
<img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/wiki/image/mobile3.png" width="300">
</p>
<br>
<br><br><br><br> 
<br><br><br><br> 
<hr>
<br><br><br><br> 
<br><br><br><br> 

# <PLOG ver.1.1.0> 

- PLOG ver1.1.0 배포일 : **2020 .08 .07 오전 1:54** <br>
    - ver1.1.1 오류 수정 : **2020 .08 .07 오후 12:50**<br><br>

테스트 계정 : ID - **test** | Password - **123456**
<br>

## :zap: ver1.1.0 의 주요 기능
### :calendar: 01 스케쥴

- 스케쥴 생성하기
  - 모든 일정 / 그룹별 일정 생성 가능
  - 생성 시 원하는 색깔(띠) 지정 가능
<br>
<img src = "https://media.giphy.com/media/d5T5CPYShJAu9rb0YY/giphy.gif" width="600"><br>
<br>

- 스케쥴 상세보기
  - 모든 일정/ 그룹별 일정 확인 가능
  - 캘린더에서 날짜(숫자) 클릭시 하단에 해당날짜의 일정, 기록 확인 가능
      - 클릭 시 해당 상세보기로 이동
      - 일정의 경우 수정/삭제 가능한 모달 오픈
      - 기록의 경우 해당 기록의 상세보기 페이지로 이동
  - 피커(작은 화면)에서 보여주기

- 스케쥴 수정하기
    - 스케쥴의 기간, 제목, 내용, 표시될 색상 등 수정 가능
<br>
<img src = "https://media.giphy.com/media/jUuQV1K7l9Bl3xmpJq/giphy.gif" width="600"><br>
<br>

- 스케쥴 삭제하기
<br>
<img src = "https://media.giphy.com/media/iFOY6MwtkgN8AXbUPZ/giphy.gif" width="600"><br>
<br><br>

### :pencil: 02 Post

- POST CRUD
  - 생성 시 노트 색깔, 일정, 카테고리 지정 가능
<br>
<img src = "https://media.giphy.com/media/lrc2jHgdN67FRqZKBa/giphy.gif" width="600"><br>
<br>

  - 노트메인화면에서 카테고리 폴더 생성 가능
    - 드래그로 노트 이동 가능
    - (파일을 드래그해서 다른 폴더 위에 올리면, 해당 폴더로 들어감)
<br>
<img src = "https://media.giphy.com/media/l23ePPebLSpSAmevJJ/giphy.gif" width="600"><br>
<br>

  - 노트의 별 모양 아이콘 클릭 시 즐겨찾기 설정 기능
    - 즐겨찾기 노트는 MyPage에서 확인 가능
<br>
<img src = "https://media.giphy.com/media/Mc6KKL3jEJAoXQNDbF/giphy.gif" width="600"><br>
<br>

  - PDF로 내보내기 기능
    1. html2canvas API를 사용해서 가상의 canvas를 생성 후 html 화면을 캔버스에 캡쳐한 사진 형식으로 불러옴.
    2. jsPDF API를 사용해 PDF 형식의 A4크기의 document 생성 후 canvas의 화질을 조절해서 파일 저장.
<br>
<img src = "https://media.giphy.com/media/RlBvAkfsCsH9CiHmJb/giphy.gif" width="600"><br>
<br>

  - 이모티콘 삽입 기능
    - 이모티콘 클릭 시 v-snackbar가 toast 형태로 "복사되었습니다!" 메세지 출력
    - html 엔티티 형식으로 DB에 저장하기 위해 DB table을 'convert to charset utf8mb4 COLLATE utf8mb4_unicode_ci;' 로 설정

  - 해시태그 클릭 시 해당 해시태그 검색으로 이동
<br>
<img src = "https://media.giphy.com/media/lqwLYVyOkQPnpNFzoO/giphy.gif" width="600"><br>
<br>

<br><br>

### :raising_hand: 03 Account

- 회원가입, 로그인 가능
- 회원가입의 경우 비밀번호를 6자리 이상 입력해야 함
    - 비밀번호는 JWT를 사용하여 token 형식으로 암호화 처리되어 저장됨
- *추후 회원가입 시 이메일 인증 링크 기능, 비밀번호 찾기 시 이메일로 비밀번호 변경 링크 전송 기능 구현 예정
<br>
<img src = "https://media.giphy.com/media/YSZeZNXv5HMKp7E7Yl/giphy.gif" width="600"><br>
<br>

<br><br>

### :mag: 04 Search

- 제목, 내용, 해시태그 기반 검색 가능
- 검색어가 포함(like sql문 사용)된 노트를 검색 결과로 출력
<br>
<img src = "https://media.giphy.com/media/RHPhTKA8PgynafvMZB/giphy.gif" width="600"><br>
<br>
<br><br>

## :rocket: Plog ver 1.0.0 과의 차이점

### :wrench: 01 개선된 기능

#### 01.0 버그 FIX

Plog ver.1에서 뜨던 콘솔에러, 버그 등 픽스

- vue에서 v-for 사용 시 key에는 객체 넣지 않도록

<br>

#### 01.1 버그 FIX

- data에 선언되어 있지 않아서 발생했던 오류들 수정

<br><br>

#### 01.1 스케쥴 기능

- 일정 띠 클릭 시 필요없는 추가 창 열리지 않게 개선
- 일정 생성 시 원하는 색깔 지정 가능
- 내가 속한 그룹의 일정만 선택해 조회 가능

<br><br>

#### 01.2 POST 기능

- POST 검색 개선
  - 내용, 해시태그별 검색 추가
- POST 시간 역순으로 정렬
- 해시태그 생성, 삭제 오류 개선

<br><br><br>

#### 01.3 Front 화면
- 토글 메뉴바
  - 스크롤 시 메뉴바도 함께 스크롤 되던 오류 해결(이제 항상 모든 메뉴 확인 가능)
- 스케쥴 메인 화면 구성 개선
  - 일정 등록 버튼 위치 상단으로 이동
  - 일정 등록 시 모달 디자인 개선
  - 오늘 일정, 오늘 기록 나타나는 부분 디자인 개선
    - 리스트 디자인 개선
- 달력 띠 
  - 클릭 시 우리 서비스와 무관한 모달 나오지 않도록 개선

<br><br>

### :tada: 02 추가된 기능

#### 02.1 스케쥴 기능
- 캘린더의 띠 색깔 지정 기능 구현

<br><br>

#### 02.2 POST 기능

- 큰화면) 에디터 이모티콘 추가
- 노트 저장 시 노트 색깔 지정 가능하도록 옵션 추가
- 카테고리 구현(폴더)
  - post 연동
  - post 이동시 drag n drop 기능 구현

- 북마크 구현(즐겨찾기)
  - post별 북마크 추가
  - 북마크 된 post 우선 정렬 구현
  - mypage에 북마크 된 post 표시

- 해시태그 클릭으로 검색 기능 구현

<br><br>

#### 02.3 Front 화면
- 메인 화면
  - 최상단으로 스크롤 이동 버튼(우측 하단에)
  - 바로가기 버튼(홈, 글쓰기 페이지로 이동 가능)
  - 네비게이션바 메뉴 클릭 방식 개선
    - 글씨 클릭 시에만 유효하던 범위를 버튼 범위로 확대
  - 하단 푸터 추가
    - 서비스 소개, 개발자 소개 페이지 로의 링크 추가

<br><br>

#### 02.4 회원 관련 기능
- Spring Security, Jwt 사용
- 로그인 & 로그아웃 & 회원 가입
  - Backend
     - 로그인(Authenticate) : 없는 회원, 비밀번호 오류면 인증(AuthenticationManager)에서 Error발생하고, Token 발급x
     - 회원의 권한 확인(Authorize) : 개인 대상 블로그이므로 하나의 Role로 지정.
     - BCryptPasswordEncoder(bcrypt 해쉬 알고리즘)사용하여, 암호화.
  - Frontend
     - 로그인 성공시, LocalStorage에 user, token 정보 저장.

<br><br>

#### 02.5 그룹 관련 기능
- 그룹 관련 서비스 페이지
  - Aboutus 탭을 Group으로 변경
  - 그룹 검색, 그룹 생성 페이지 추가
    - 검색 페이지 : 동적 클래스를 활용해 UX/UI 에 변화
    - 생성 페이지 : 필드 구현 & 프론트에서 1차로 처리
  - 그룹 상세보기 페이지는 서비스 이용 제한(아직 구현 중)

<br><br><br><br>
<br><br><br><br>
<hr>
<br><br><br><br> 
<br><br><br><br> 









# <PLOG ver.2.0.0> 

- PLOG ver2.0.0 배포일 : **2020 .08 .13 오후 5:37** <br>

테스트 계정 : ID - **test** | Password - **123456**
<br>

# :zap: ver2.0.0 의 변화

<br>

## :tada: 추가된 기능

<br>


- ## :family: 01 Group
  - ### :heavy\_check\_mark: 01.1 Group 생성 기능 추가
    - : Post와 Schedule을 공유하는 Group 생성 기능을 추가. 생성시엔 그룹명, 입장코드, 소개를 작성하고 그룹 color를 선택해야한다. 그룹 color는 일정의 default color로 설정된다.
  - <img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/gif/%EB%85%B9%ED%99%94_2020_08_18_23_54_55_295.gif" width="600" border="10"><br><br><br>

  - ### :heavy\_check\_mark: 01.2 Group 디테일 페이지 추가
    - : 사용자가 가입한 Group의 상세보기 페이지 추가. 해당 페이지에서는 Group Note를 확인할 수 있고 Schedule 페이지에서는 상단의 DropBox로 전체/개인/Group별 일정을 확인할 수 있다.
  - <img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/gif/%EB%85%B9%ED%99%94_2020_08_19_00_02_18_79.gif" width="600"><br><br><br>

  - ### :heavy\_check\_mark: 01.3 Group 검색 기능 추가
    - : 자신이 가입한 Group을 제외하고 Group을 검색할 수 있다. 검색 후 입장코드를 입력하면 그룹에 가입할 수 있다.
  - <img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/gif/%EB%85%B9%ED%99%94_2020_08_19_02_16_45_450.gif" width="600"><br><br><br>

<br>

- ## :raising_hand: 02 MyPage

  - ### :heavy\_check\_mark: 02.1 MyPage 페이지 추가
    - : 사용자의 정보를 볼 수 있는 MyPage를 추가.
  - <img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/gif/%EB%85%B9%ED%99%94_2020_08_19_02_19_36_545.gif" width="600" style="border:solid 2px"><br><br><br>

  - ### :heavy\_check\_mark: 02.2 MyPage 태그 시각화 페이지 추가
    - : 사용자가 노트 작성 시에 추가하였던 태그를 그래프, WordCloud 등 시각화하여 확인할 수 있다.
  - <img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/gif/%EB%85%B9%ED%99%94_2020_08_19_02_20_15_779.gif" width="600"><br><br><br>

  - ### :heavy\_check\_mark: 02.3 로그아웃, 회원 탈퇴 기능 추가
    - : 로그아웃과 회원 탈퇴 버튼/기능이 MyPage의 왼쪽 하단 More... 부분에 추가되었다.
  - <img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/gif/%EB%85%B9%ED%99%94_2020_08_19_02_20_51_819.gif" width="600"><br><br><br>

<br>

- ## :eyes: 03 Guest를 위한 페이지

  - ### :heavy\_check\_mark: 03.1 About Us 페이지 추가
    - : 비회원이어도 볼 수 있는 PLOG를 소개하는 페이지를 추가.
  - <img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/gif/%EB%85%B9%ED%99%94_2020_08_19_02_36_54_180.gif" width="600" border="10"><br><br><br>

  - ### :heavy\_check\_mark: 03.2 How To 페이지 추가.
    - : PLOG 노트 작성시에 사용되는 MarkDown 형식의 에디터를 사용하는 방법을 담은 페이지를 추가.
  - <img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/gif/%EB%85%B9%ED%99%94_2020_08_19_02_37_34_989.gif" width="600"><br><br><br>

  - ### :heavy\_check\_mark: 03.3 Gallery 페이지 추가
    - : PLOG의 이용 화면을 담아놓은 페이지 추가.
  - <img src = "https://plog-image.s3.ap-northeast-2.amazonaws.com/gif/%EB%85%B9%ED%99%94_2020_08_19_02_38_14_141.gif" width="600"><br><br><br>
<br><br><br><br>
<hr>
<br><br><br><br> 
<br><br><br><br> 

- PLOG ver2.1.0 배포일 : **2020 .08 .21 오후 10:51** <br>
테스트 계정 : ID - **ssafy** | Password - **123456**

<br>

# :zap: ver2.1.0 의 변화

<br>

## :tada: 추가된 기능

### 회원(로그인) - ID, 비밀번호 찾기

- DB에 회원정보가 있다면, SMTP를 사용하여 메일 발송.
- ID 찾기 : 가입된 Email이 있다면, 그 Email로 회원의 ID 정보를 발송.
- 비밀번호 찾기 : 가입된 ID와 Email이 일치하면, 기입된 Email로 새로운 비밀번호를 발송.

### 회원(회원가입) - 회원 중복 체크

- 회원 가입 시, 이미 있는 ID와 Email이라면, Dialog 알람창으로 경고.
- 각 입력 필드에 대해, Validation 적용.

### 회원(프로필) - 프로필 수정, 탈퇴 기능

- Profile 페이지에 Update 버튼을 눌러, 회원 정보 수정 가능.
- 회원 정보 수정 시, 기존 비밀번호나 변경할 비밀번호 필수 기입.
- 회원 탈퇴 시, 정말 탈퇴할지 한 번 더 물어보고, 탈퇴 진행.

### 그룹 - 시각화/멤버 관리 등

- 그룹 상세보기 페이지 자체 디자인 변경
- 멤버 별 포스트 수를 확인할 수 있는 탭 추가
- 호스트의 멤버 탈퇴(강퇴) 기능, 멤버의 그룹 탈퇴 기능


<br><br>
## :wrench: 개선된 기능

### 라우터 변경 시 슬라이드 효과

- 다른 라우터로 페이지 이동 시 부드럽게 페이지가 변환되도록 개선



### 페이지 디자인 전면 수정

- 노트 상세보기 페이지
- 노트 검색 페이지(노트 출력 방식)
- 그룹 메인 페이지
  - 그룹 리스트를 슬라이드 방식으로 디자인 변경
- 그룹 상세보기 페이지
- 반응형(작은 화면) 마이페이지
- 반응형(작은 화면) 그룹 메인페이지
- 반응형(작은 화면) 그룹 상세보기 페이지



### 스케쥴 띠 클릭 활성화

- 달력에서 날짜(숫자)를 클릭해야만 볼 수 있던 일정 상세보기를 띠 클릭을 통해서도 확인할 수 있도록 개선



### 예외처리

- 기능 전반에 걸쳐 데이터가 없을 경우과 있을 때에 적절히 다른 문구를 화면에 출력할 수 있도록 처리.



### 탭(활성화) 상태 동기화

- 다른 페이지에 있을 경우 다른 상단 메뉴 탭이 활성화되지 않도록 구현



### 스크롤 이동

- 새로운 라우터로 화면 전환 시 스크롤을 최상단으로 이동시켰음
- 스케쥴 날짜 클릭 시, 해당 날짜의 일정과 기록을 확인할 수 있도록 스크롤 하단 이동 처리



### 화면 추가 구성

- footer에 aboutus, developers, license 버튼 활성화
- 각 버튼에 맞는 페이지로 이동하도록 최종 구현



### 모달 위치

- 좌측 상단에 뜨던 일부 모달의 위치를 화면 정중앙으로 이동



### 노트 메인 페이지 - 퀵 메뉴

- 좌측 중앙에 폴더 생성, 새글 쓰기, 노트 검색 아이콘으로 빠른 바로가기 메뉴 생성




<br><br><br><br>
<br><br><br><br>





