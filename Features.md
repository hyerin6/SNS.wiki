<br />

## User

(1) 사용자가 `카카오 로그인`하면 SNS 서비스에 가입/로그인을 시작할 수 있습니다. 

(2) Authorization code가 요청되고     
사용자가 카카오에 인증되면 콜백 URL로 Authorization code가 전달되면 Access Token을 발급받습니다.     
 
(3) Access Token으로 사용자 정보를 확인하고 서버에서 JWT Token을 발급합니다. 

(4) JWT Refresh Token은 Redis에 저장되고 JWT Access Token은 client에 전달됩니다. 

(5) 사용자는 요청마다 JWT Access Token을 헤더에 담아 요청하고 서버는         
`JwtInterceptor`에서 Access Token과 Redis의 Refresh Token 값을 검증합니다.          

(6) 검증 실패, 유효 시간 만료, 미가입 사용자는 로그인 view로 redirect 됩니다. 

<br />

#### API 
* GET `/api/myInfo`
* GET `/api/user/{id}`

<br />
<br />

## Follow

내가 원하는 사용자를 구독하고 구독 취소할 수 있습니다.

나를 팔로우하는 Followers 목록과 내가 팔로우하는 Followings 목록을 제공합니다.  

<br />

#### API 
* GET `/api/follow/{followingId}`
* GET `/api/follow/{followingId}`
* GET `/api/followers`
* GET `/api/followings`

<br />
<br />

## Posting 
게시글 작성, 조회, 수정, 삭제 기능을 제공합니다. 

이미지는 작성 시에만 첨부할 수 있고 수정은 텍스트(context)만 가능합니다. 

<br />

#### API 
* POST `/api/post`
* GET `/api/post/{id}`
* PUT `/api/post/{id}`
* DELETE `/api/post/{id}`
* POST `/api/posts`
* POST `/api/posts/{userId}`

<br />
<br />

## Comments

댓글, 대댓글 기능을 제공합니다. 

수정을 불가능하고 삭제 후 다시 작성할 수 있습니다. 

<br />

#### API 
* POST `/api/comment`
* DELETE `/api/comment/{id}`
* GET `/api/comments/{postId}`

<br />
<br />

## Timeline

내가 팔로우하는 사용자들의 게시글을 보여주는 기능을 제공합니다. 

<br />

#### API 
* POST `/api/feed`

<br />
<br />

## Heart

게시글, 댓글에 좋아요 기능을 제공합니다. 

<br />

#### API 
* POST `/api/like`
* DELETE `/api/like/{id}`

<br />

## Search

게시글 본문 내용으로 검색하는 기능을 제공합니다. 

<br />

#### API 
* POST `/api/posts/search`  

<br />
