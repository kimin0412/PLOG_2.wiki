# PLOG ver.1.0.0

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
