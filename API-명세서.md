# API 명세서

## 1. 게시글 관련 API

### 1.1. 게시글 작성

#### 엔드포인트
`POST /api/post/create`

#### 설명
새로운 게시글을 작성하고 이미지를 업로드합니다.

#### 요청
- **Headers**
  - Authorization: Bearer {idToken}
- **Body (FormData)**
  - title: 제목
  - content: 내용
  - genres: 장르 배열 (JSON 문자열)
  - moods: 분위기 배열 (JSON 문자열)
  - rating: 별점 (1-5)
  - isPrivate: 비공개 여부 ("true" 또는 "false")
  - images: 이미지 파일 배열

#### 응답
- **성공 (201)**
```json
{
  "success": true,
  "postId": "게시글 ID"
}
```
- **실패**
  - 401: 인증되지 않은 사용자
  - 400: 유효하지 않은 입력값
  - 500: 서버 오류

#### 참고사항
- 이미지는 자동으로 압축되어 저장됩니다.
- 이미지 크기는 1280x1280 이내로 리사이징됩니다.

### 1.2. 게시글 수정

#### 엔드포인트
`POST /api/post/update/[postId]`

#### 설명
기존 게시글의 내용을 수정하고 이미지를 추가/삭제합니다.

#### 요청
- **Headers**
  - Authorization: Bearer {idToken}
- **Parameters**
  - postId: 게시글 ID
- **Body (FormData)**
  - title: 제목
  - content: 내용
  - genres: 장르 배열 (JSON 문자열)
  - moods: 분위기 배열 (JSON 문자열)
  - rating: 별점 (1-5)
  - isPrivate: 비공개 여부
  - images: 새로운 이미지 파일 배열
  - remainingImages: 유지할 기존 이미지 URL 배열 (JSON 문자열)

#### 응답
- **성공 (200)**
```json
{
  "success": true,
  "postId": "게시글 ID"
}
```
- **실패**
  - 401: 인증되지 않은 사용자
  - 403: 수정 권한 없음
  - 404: 존재하지 않는 게시글
  - 400: 유효하지 않은 입력값
  - 500: 서버 오류

### 1.3. 게시글 삭제

#### 엔드포인트
`DELETE /api/post/delete/[postId]`

#### 설명
게시글을 소프트 삭제 처리합니다.

#### 요청
- **Headers**
  - Authorization: Bearer {idToken}
- **Parameters**
  - postId: 게시글 ID

#### 응답
- **성공 (200)**
```json
{
  "success": true,
  "message": "게시글이 삭제되었습니다."
}
```
- **실패**
  - 401: 인증되지 않은 사용자
  - 403: 삭제 권한 없음
  - 404: 존재하지 않는 게시글
  - 500: 서버 오류

#### 참고사항
- 실제 삭제가 아닌 isDeleted 플래그를 true로 설정
- 저장된 이미지는 실제로 삭제됨

### 1.4. 게시글 목록 조회

#### 엔드포인트
`GET /api/post/read/[userId]`

#### 설명
특정 사용자의 게시글 목록을 페이지네이션하여 조회합니다.

#### 요청
- **Headers**
  - Authorization: Bearer {idToken} (선택)
- **Parameters**
  - userId: 사용자 ID
- **Query**
  - cursor: 마지막으로 조회한 게시글 ID
  - limit: 페이지당 게시글 수 (기본값: 10)

#### 응답
- **성공 (200)**
```json
{
  "posts": [
    {
      "id": "게시글 ID",
      "title": "제목",
      "content": "내용",
      "createdAt": "생성일시",
      "updatedAt": "수정일시",
      "authorId": "작성자 ID",
      "authorName": "작성자 이름",
      "imageUrls": ["이미지 URL 배열"],
      "isPrivate": false,
      "sparkCount": 0,
      "comments": [],
      "dreamGenres": ["장르 배열"],
      "dreamMoods": ["분위기 배열"],
      "dreamRating": 5
    }
  ],
  "nextCursor": "다음 페이지 커서",
  "hasMore": true
}
```
- **실패**
  - 400: 유효하지 않은 커서
  - 500: 서버 오류

#### 참고사항
- 비로그인 사용자는 공개 게시글만 조회 가능
- 본인 게시글은 비공개 게시글도 조회 가능

### 1.5. 게시글 검색

#### 엔드포인트
`GET /api/post/search`

#### 설명
게시글을 검색하고 필터링합니다.

#### 요청
- **Query**
  - q: 검색어
  - genre: 장르 필터
  - mood: 분위기 필터
  - page: 페이지 번호 (기본값: 0)
  - limit: 페이지당 결과 수 (기본값: 10)

#### 응답
- **성공 (200)**
```json
{
  "posts": [
    {
      "id": "게시글 ID",
      "title": "제목",
      "content": "내용",
      // ... 게시글 정보
    }
  ],
  "totalPages": 10,
  "totalHits": 100
}
```
- **실패**
  - 500: 서버 오류

#### 참고사항
- Algolia 검색 엔진 사용
- 삭제되거나 비공개인 게시글은 검색 결과에서 제외

### 1.6. 게시글 상세 조회

#### 엔드포인트
`GET /api/post/search/[postId]`

#### 설명
특정 게시글의 ID로 게시글을 조회하는 API입니다.

#### 요청
- **Headers**
  - Authorization: Bearer {idToken} (선택)
- **Parameters**
  - postId: 게시글 ID

#### 응답
- **성공 (200)**
```json
{
  "post": {
    "id": "게시글 ID",
    "title": "제목",
    "content": "내용",
    // ... 게시글 상세 정보
  }
}
```
- **실패**
  - 403: 접근 권한 없음
  - 404: 존재하지 않는 게시글
  - 500: 서버 오류

## 2. 인증 관련 API

### 2.1. 회원가입

#### 엔드포인트
`POST /api/join`

#### 설명
새로운 사용자를 등록합니다.

#### 요청
- **Headers**
  - Authorization: Bearer {idToken}
- **Body**
```json
{
  "userId": "사용자 ID",
  "userName": "사용자 이름",
  "year": "출생연도",
  "month": "출생월",
  "day": "출생일",
  "profileImage": "프로필 이미지 (Base64)",
  "bio": "자기소개",
  "theme": "테마"
}
```

#### 응답
- **성공 (200)**
```json
{
  "success": true,
  "message": "사용자가 성공적으로 등록되었습니다.",
  "userId": "사용자 ID",
  "uid": "Firebase UID",
  "email": "이메일"
}
```
- **실패**
  - 400: 필수 정보 누락
  - 401: 이미 등록된 사용자
  - 500: 서버 오류

### 2.2. 로그인

#### 엔드포인트
`POST /api/auth/login`

#### 설명
사용자 로그인 처리 및 세션 쿠키를 설정합니다.

#### 요청
- **Body**
```json
{
  "idToken": "Firebase ID 토큰"
}
```

#### 응답
- **성공 (200)**
```json
{
  "success": true
}
```
- **실패**
  - 401: 인증 실패
  - 500: 서버 오류

#### 참고사항
- 쿠키 유효기간: 7일
- HttpOnly, Secure 옵션 적용

### 2.3. 로그아웃

#### 엔드포인트
`POST /api/auth/logout`

#### 설명
로그아웃 처리 및 세션 쿠키를 삭제합니다.

#### 응답
- **성공 (200)**
```json
{
  "success": true
}
```
- **실패**
  - 500: 서버 오류

### 2.4. 사용자 인증 확인

#### 엔드포인트
`GET /api/auth/verify`

#### 설명
사용자의 인증 상태와 기본 정보를 확인합니다.

#### 요청
- **Headers**
  - Authorization: Bearer {idToken}

#### 응답
- **성공 (200)**
```json
{
  "exists": true,
  "userId": "사용자 ID",
  "userName": "사용자 이름",
  "via": "로그인 제공자",
  "uid": "Firebase UID"
}
```
- **실패**
  - 401: 유효하지 않은 토큰
  - 500: 서버 오류

## 3. 기타 API

### 3.1. 프로필 이미지 업로드

#### 엔드포인트
`POST /api/account/avatar`

#### 설명
사용자 프로필 이미지를 업로드하고 처리합니다.

#### 요청
- **Headers**
  - Authorization: Bearer {idToken}
- **Body**
```json
{
  "image": "Base64 인코딩된 이미지",
  "uid": "Firebase UID"
}
```

#### 응답
- **성공 (200)**
```json
{
  "fileName": "저장된 파일명",
  "url": "이미지 URL"
}
```
- **실패**
  - 401: 인증되지 않은 사용자
  - 500: 업로드 실패

#### 참고사항
- 이미지 크기: 최대 800x800
- JPEG 포맷으로 변환
- 품질: 80%

### 3.2. 서버 시간 조회

#### 엔드포인트
`GET /api/today`

#### 설명
서버 기준 현재 날짜와 시간을 조회합니다.

#### 응답
- **성공 (200)**
```json
{
  "date": "ISO 문자열",
  "year": 2024,
  "month": 12,
  "day": 4
}
```