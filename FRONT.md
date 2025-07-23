각각의 app에서 `templates/`, `static/` 폴더를 생성, 사용자가 볼 수 있는 GUI 환경을 구성.

# Templates/ 
Django를 통해 `.html`파일들을 따로 관리.
## 📚 BOOKS
- search  
`검색 -> 검색 결과(출력) -> 책 데이터 선택 및 저장`의 로직을 수행하는 html.  
<img width="500" alt="스크린샷 2025-07-23 오후 3 32 49" src="https://github.com/user-attachments/assets/63935bfa-1ab8-49f1-afa3-158114ad0bf9" />   

검색 결과에서 원하는 책 정보를 선택, 및 등록  

<img width="500" alt="스크린샷 2025-07-23 오후 3 33 18" src="https://github.com/user-attachments/assets/c0657e3e-883c-4c82-bfe7-36b45cf1ad93" />  

Database에 성공적인 저장이 되었을 경우 > 성공 메시지 + book_list 페이지로 이동.  

- book_list  
DB에 저장된 책 데이터 정보들을 `<table>`로 정리.  
<img width="500" alt="스크린샷 2025-07-23 오후 3 24 23" src="https://github.com/user-attachments/assets/d89d8d5a-c9d7-4bc8-b502-638b60d22ccd" />

## User

