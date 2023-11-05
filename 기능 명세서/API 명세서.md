API 명세서

| API                            |     Method     | 로그인 필요 여부 | 설명                                                           | 비고                                                              |
| :----------------------------- | :------------: | :--------------: | :------------------------------------------------------------- | :---------------------------------------------------------------- |
| 메인페이지                     |                |                  |                                                                |                                                                   |
| `/`                            |     `GET`      |        X         | 메인 페이지                                                    | `blog/`으로 리다이렉트                                            |
| 블로그 `blog/`                 |                |                  |                                                                |                                                                   |
| `create/`                      |     `POST`     |        O         | 새로운 게시물은 작성하는 API                                   |                                                                   |
| ``                             |     `GET`      |        X         | 모든 게시물을 조회할수 있는 API.                               |                                                                   |
| `<int:pk>`                     |     `GET`      |        X         | 게시물 상세 페이지. 수정/삭제할수 있고 댓글,대댓글을 작성 가능 |                                                                   |
| `<int:pk>/update/`             |     `POST`     |        O         | 게시물을 수정하고,수정된 데이터를 DB에 반영하는 API            |                                                                   |
| `<int:pk>/delete`              |     `POST`     |        O         | 게시글을 삭제하는 API                                          |                                                                   |
| `<int:pk>/like`                |     `POST`     |        O         | 게시글에 좋아요/좋아요 취소를 할수 있는 API                    |                                                                   |
| `search/?q={}?&sort={}`        |     `GET`      |        X         | `query`가 포함된 게시글을 `sort`으로 정렬하여 검색하는 API     |                                                                   |
| `category/<int:c_pk>/?sort={}` |     `GET`      |        X         | 카테고리로 블로그/게시글을 `sort`으로 정렬하여 나열하는 API    |                                                                   |
| `myblog`                       |     `GET`      |        O         | 유저가 작성한 모든 게시물을 확인 할수 있는 API                 |                                                                   |
| 댓글 `blog/<int:pk>/`          |                |                  |                                                                |                                                                   |
| ``                             |     `GET`      |        X         | 게시글의 모든 댓글을 조회 하는 API                             |                                                                   |
| `add/`                         |     `POST`     |        O         | 게시물에 새로운 댓글 추가하는 API                              |                                                                   |
| `<int:comment_pk>/`            | `PUT`,`DELETE` |        O         | 댓글을 수정/삭제하는 API                                       | `View`와 `JsonResponse`를 사용하여 구현, 하나의 `class`에서 처리  |
| `<int:comment_pk>/reply/`      |     `POST`     |        O         | 댓글에 새로운 대댓글 추가하는 API                              |                                                                   |
| `reply/<int:reply_pk>/`        | `PUT`,`DELETE` |        O         | 대댓글을 수정하거나 삭제 하는 API                              | `View`와 `JsonResponse`를 사용하여 구현, 하나의 `class`에서 처리  |
| 계정 `accounts/`               |                |                  |                                                                |                                                                   |
| `myinfo/`                      |     `GET`      |        O         | 유저 정보를 제공하는 API                                       |                                                                   |
| `myinfo/update/`               |     `POST`     |        O         | 유저 정보를 수정하는 API                                       |                                                                   |
| `change-password/`             |     `POST`     |        O         | 유저 비밀번호를 변경하는 API                                   |                                                                   |
| `signup/`                      |     `POST`     |        O         | 회원 가입 API                                                  | Django에서 제공하는 `User`객체를 사용하지 않고 직접 구현하여 사용 |
| `login/`                       |     `POST`     |        O         | 로그인 API                                                     |                                                                   |
| `logout/`                      |     `POST`     |        O         | 로그아웃 API                                                   |                                                                   |
| `token/`                       |     `GET`      |        O         | 유저의 CSRF 토큰을 발급 하는 API                               | 댓글 API를 사용할떄 필요                                          |
