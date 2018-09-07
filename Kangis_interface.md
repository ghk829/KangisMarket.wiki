## Kangis System Interface

- User
- Artwork
- Comment
- Page Layout

### 1. User

- 기본 유저 정보

  - 이름
  - 닉네임
  - 핸드폰 번호
  - 주소

- 권한 관리

  각 유저는 자신의 게시글, 댓글만 CRUD 가능하다

- 관계
  
  Belongs_to:  - 

  Has_many: Artworks, Comments

### 2. Artwork

- 각 Artwork 는 *좋아요, 댓글 수, 작가의 말, 작품 설명, 감정가* 를 가진다.
- 1명의 Artist(User)에 속해있고, M개의 Comments를 가진다.
- 관계

  Belongs_to: User(Artist)

  Has_many: Comments

### 3. Comment

- 모든 코멘트는 작품 설명 아래에서 자유롭게 토론 가능한 공간이다
- 작품 내용과 무관한 댓글은 신고를 통해 블라인드 처리되고, 이후 관리자에 의해 삭제
- 1명의 User와 1개의 ArtWork에 속해있다.
- 관계

  Belongs_to: User, Artwork

  Has_many: -

### 4. Page layout
https://github.com/sociablesasha/SHOP-Template.git