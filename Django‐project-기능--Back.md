👤 USERS

🔗 시스템 로직 -> views.py

🔐 인증 시스템
- Django 기본 Session Authentication 사용 (세션 기반 로그인)
- 로그인한 사용자만 회원정보 페이지 접근 가능 @login_required
- 메시지 프레임워크를 활용한 사용자 피드백 처리

 📝 회원가입 
기능 설명
- 사용자가 입력한 회원정보를 기반으로 새 유저 생성
- 회원가입 성공 시 로그인 페이지로 리다이렉트
- 폼 유효성 검사 실패시 에러 메시지 출력

👤 회원정보 조회 
기능 설명
- 로그인한 사용자의 username, email 정보를 출력
- get 요청만 허용됨
- 로그인 상태를 전제로 함 @login_required

📚 BOOKS
🗂️ Form >>> forms.py
사용자로부터 검색 키워드를 폼 형식으로 받음

🌐 Google Books API >>> utils.py
사용자 입력을 기반으로 Google Books API 호출
- API : https://www.googleapis.com/books/v1/volumes
- 검색 조건 : 제목 기준 검색

검색 결과(책 제목, 저자, 이미지, 설명 등)를 받아옴(api 키값 기준)

🛢️ Models 정의 >>> models.py
- 책 정보를 저장하는 모델 정의
  - 예: 제목,저자,썸네일, ISBN 등 
모델 특징
- google books api 응답에 맞춘 필드

 📖 책 검색 — search_book(request)
기능 설명
사용자로부터 책 제목을 입력받아 검색

DB에 해당 제목이 존재하면 DB 결과 출력

없으면 Google Books API를 통해 검색 후 결과 출력

검색 결과는 JSON 형태로 프론트에 전달

같은 화면에서 삭제도 가능

📥 책 저장 — save_selected_books(request)
기능 설명
검색 결과 중 선택된 책만 사용자 DB에 저장

중복 저장 방지: get_or_create 사용

저장 기준은 isbn (고유 식별자)

데이터 흐름
프론트에서 전달된 book_data_json(검색 결과 전체)

선택된 ISBN 리스트 (selected_books)

📚 저장된 책 목록 — book_list(request)
기능 설명
로그인한 사용자가 저장한 책 리스트 출력

DB에서 해당 유저의 책만 필터링

백엔드 흐름 로그인 -> 책검색 -> 검색 결과 표시 -> 선택된 책 저장 -> 내책 목록 확인