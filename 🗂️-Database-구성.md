# 🛢️ SQLite
Django에서 기본적으로 사용할 수 있는 DB를 선택.
## 👤 Table User
별도의 user 테이블이 아닌 장고 내에 생성 되어있는 테이블을 사용.
## 📚 Table Book
### 👤 user
유저 정보/ForeignKey(user_id)
`models.ForeignKey(User, on_delete=models.CASCADE, related_name='books')`
### 📚 title
책 제목
`models.CharField(max_length=50)`
### ✍🏼 authors
저자
`models.CharField(max_length=100, blank=True)`
### 📅 published_date
출판년도
`models.CharField(max_length=20, blank=True, null=True)`
### 📝 description
책 관련 설명
`models.TextField(blank=True, null=True)`
### 🖼️ thumbnail
책 커버 이미지
`models.URLField(blank=True)`
### 🔢 isbn
국제표준도서번호
`models.CharField(max_length=20, blank=True, default='unknown')`
### 🏢 publisher
출판사
`models.CharField(max_length=100, blank=True, default="미상")`
