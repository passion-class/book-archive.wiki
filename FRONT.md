각각의 app에서 `templates/`, `static/` 폴더를 생성, 사용자가 볼 수 있는 GUI 환경을 구성.

# Templates/ 
Django를 통해 `.html`파일들을 따로 관리.
## 📚 BOOKS
### search  
> `검색 -> 검색 결과(출력) -> 책 데이터 선택 및 저장`의 로직을 수행하는 html.  

html의 `<form>`형식에서 장고의 form으로 데이터를 받아서 백엔드단에서 요청을 처리.
<img width="500" alt="스크린샷 2025-07-23 오후 3 32 49" src="https://github.com/user-attachments/assets/63935bfa-1ab8-49f1-afa3-158114ad0bf9" />   

검색 결과에서 원하는 책 정보를 선택, 및 등록  

<img width="500" alt="스크린샷 2025-07-23 오후 3 33 18" src="https://github.com/user-attachments/assets/c0657e3e-883c-4c82-bfe7-36b45cf1ad93" />  

Database에 성공적인 저장이 되었을 경우 > 성공 메시지 + book_list 페이지로 이동.  

### book_list  
DB에 저장된 책 데이터 정보들을 `<table>`로 정리.  
<img width="500" alt="스크린샷 2025-07-23 오후 3 24 23" src="https://github.com/user-attachments/assets/d89d8d5a-c9d7-4bc8-b502-638b60d22ccd" />

## 👤 USER
### signup
회원가입에 필요한 정보를 장고의 form 형식으로 사용자에게 데이터를 받음.  
입력란을 `<table>`태그 통해서 정렬.  
<img width="500" alt="스크린샷 2025-07-23 오전 8 55 31" src="https://github.com/user-attachments/assets/b2ef25cf-1eef-4cc0-b13e-1b8065cd6f05" />  

### my_info
유저 폼에 저장되어있는 정보를 `<table>`로 정리해 출력.  
<img width="500" alt="스크린샷 2025-07-23 오전 8 57 04" src="https://github.com/user-attachments/assets/bc7dc3fe-b43b-43bf-8636-d4a997c97d1f" />  

## ⚙️ COMMON
### login
html에서 input으로 로그인 데이터를 views.py로 보내 장고의 로그인 기능으로 연결.  
<img width="500" alt="스크린샷 2025-07-23 오전 9 05 35" src="https://github.com/user-attachments/assets/acd6d54e-ef57-4706-87f4-35db380a8269" />

## 🏠 Home
시작 버튼으로 회원가입 연결.

## 🔎 부가사항
### 성공 및 에러 메세지 출력. 
장고의 messages 메세지 프레임워크를 통해서 부트스트랩 '토스트'기능으로 미니 알림창으로 안내.  
<img width="500" alt="스크린샷 2025-07-23 오전 8 59 18" src="https://github.com/user-attachments/assets/9e8a1275-c871-4eb1-a934-cedb8f7ebe45" />  
예시) 로그아웃, 로그인화면으로 이동하면서 로그아웃 완료 메세지 출력.
