# API 명세서

## 목차

### 1. 인증 API
- 1.1. [로그인 (`POST /api/auth/login`)](#로그인-login)
- 1.2. [로그아웃 (`POST /api/auth/logout`)](#로그아웃-logout)
- 1.3. [사용자 인증 확인 (`GET /api/auth/verify`)](#사용자-인증-확인-verify)

### 2. 회원가입 API
- 2.1. [회원가입 (`POST /api/join`)](#회원가입-join)

### 3. 계정 API
- 3.1. [프로필 이미지 업로드 (`POST /api/account/avatar`)](#프로필-이미지-업로드)

### 4. 게시글 API
- 4.1. [게시글 작성 (`POST /api/post/create`)](#게시글-작성)
- 4.2. [사용자별 게시글 목록 조회 (`GET /api/post/read/[userId]`)](#사용자별-게시글-목록-조회)
- 4.3. [게시글 검색 (`GET /api/post/search`)](#게시글-검색)

## 1. 인증 API

### 1.1. 로그인 (Login)

**엔드포인트:** `/api/auth/login`

**메서드:** `POST`

**설명**  
사용자 인증 후 RefreshToken을 쿠키에 저장하는 엔드포인트입니다.

#### Request

**Headers**
```
Content-Type: application/json
```

**Body**
```json
{
  "refreshToken": "string"  // Firebase 인증 후 받은 리프레시 토큰
}
```

#### Response

**성공 시 (200 OK)**
```json
{
  "success": true
}
```

**쿠키 설정**
- Name: `auth_token`
- Value: `{refreshToken}`
- 옵션:
  - httpOnly: true
  - secure: production 환경에서만 true
  - sameSite: "lax"
  - maxAge: 7일 (604800초)
  - path: "/"

#### Error Responses

**서버 에러 (500 Internal Server Error)**
```json
{
  "error": "Internal Server Error"
}
```

### 1.2. 로그아웃 (Logout)

**엔드포인트:** `/api/auth/logout`

**메서드:** `POST`

**설명**  
사용자의 인증 토큰을 제거하여 로그아웃을 수행하는 엔드포인트입니다.

#### Request
요청 본문이 필요하지 않습니다.

#### Response

**성공 시 (200 OK)**
```json
{
  "success": true
}
```

**쿠키 변경**
- `auth_token` 쿠키가 삭제됩니다.

#### Error Responses

**서버 에러 (500 Internal Server Error)**
```json
{
  "error": "Internal Server Error"
}
```

### 1.3. 사용자 인증 확인 (Verify)

**엔드포인트:** `/api/auth/verify`

**메서드:** `GET`

**설명**  
Firebase ID 토큰을 검증하고 사용자의 존재 여부와 정보를 확인하는 엔드포인트입니다.

#### Request

**Headers**
```
Authorization: Bearer {firebase_id_token}
```

#### Response

**성공 시 - 사용자 존재 (200 OK)**
```json
{
  "exists": true,
  "userId": "string",
  "userName": "string",
  "email": "string",
  "via": "string",  // 로그인 제공자 (예: google.com, password)
  "uid": "string"   // Firebase UID
}
```

**성공 시 - 사용자 미존재 (200 OK)**
```json
{
  "exists": false
}
```

#### Error Responses

**인증 오류 (401 Unauthorized)**
```json
{
  "exists": false
}
```

**서버 에러 (500 Internal Server Error)**
```json
{
  "exists": false
}
```

## 2. 회원가입 API

### 2.1. 회원가입 (Join)

**엔드포인트:** `/api/join`

**메서드:** `POST`

**설명**  
신규 사용자 정보를 등록하고 프로필 이미지를 업로드하는 엔드포인트입니다.

#### Request

**Headers**
```
Authorization: Bearer {firebase_id_token}
Content-Type: application/json
```

**Body**
```json
{
  "userId": "string",         // 필수
  "userName": "string",       // 필수
  "year": "number",          // 필수
  "month": "number",         // 필수
  "day": "number",           // 필수
  "profileImage": "string",   // 선택, Base64
  "bio": "string",           // 선택
  "theme": "string"          // 선택
}
```

#### Response

**성공 시 (200 OK)**
```json
{
  "success": true,
  "message": "사용자가 성공적으로 등록되었습니다.",
  "userId": "string",
  "uid": "string",
  "email": "string"
}
```

#### Error Responses

**필수 정보 누락 (400 Bad Request)**
```json
{
  "success": false,
  "message": "필수 정보가 누락되었습니다."
}
```

**이미 등록된 사용자 (401 Unauthorized)**
```json
{
  "success": false,
  "message": "이미 등록된 사용자입니다."
}
```

**서버 에러 (500 Internal Server Error)**
```json
{
  "success": false,
  "message": "사용자 등록 중 오류가 발생했습니다.",
  "error": "error message"
}
```

#### 데이터베이스 저장 정보
```json
{
  "userId": "string",
  "userName": "string",
  "birthDate": "Date",
  "profileImageFileName": "string",
  "profileImageUrl": "string",
  "bio": "string",
  "theme": "string",
  "createdAt": "Date",
  "updatedAt": "Date",
  "email": "string",
  "via": "string"
}
```

## 3. 계정 API

### 3.1. 프로필 이미지 업로드

**엔드포인트:** `/api/account/avatar`

**메서드:** `POST`

**설명**  
사용자의 프로필 이미지를 업로드하고 처리하는 엔드포인트입니다. 이미지는 리사이징 및 압축 처리 후 Firebase Storage에 저장됩니다.

#### Request

**Headers**
```
Authorization: Bearer {firebase_id_token}
Content-Type: application/json
```

**Body**
```json
{
  "image": "string",  // Base64 인코딩된 이미지 데이터
  "uid": "string"     // 사용자 UID
}
```

**제한사항**
- 최대 요청 크기: 10MB
- 이미지 처리:
  - 최대 크기: 800x800 픽셀
  - 포맷: JPEG
  - 품질: 80%

#### Response

**성공 시 (200 OK)**
```json
{
  "fileName": "string",  // UUID로 생성된 파일명 (확장자 제외)
  "url": "string"        // 이미지 다운로드 URL
}
```

#### Error Responses

**인증 오류 (401 Unauthorized)**
```json
{
  "error": "Invalid token"
}
```

**업로드 실패 (500 Internal Server Error)**
```json
{
  "error": "Upload failed"
}
```

#### 처리 프로세스
1. Firebase ID 토큰 검증
2. Base64 이미지 데이터 디코딩
3. 이미지 리사이징 및 압축 (sharp 라이브러리 사용)
4. Firebase Storage에 업로드
5. 공개 다운로드 URL 생성

## 4. 게시글 API

### 4.1. 게시글 작성

**엔드포인트:** `/api/post/create`

**메서드:** `POST`

**설명**  
새로운 게시글을 작성하고 이미지를 업로드하는 엔드포인트입니다. 이미지는 압축 처리 후 Firebase Storage에 저장됩니다.

#### Request

**Headers**
```
Authorization: Bearer {firebase_id_token}
```

**Body (multipart/form-data)**
```
title: string               // 게시글 제목
content: string            // 게시글 내용 (필수)
genres: string            // JSON 문자열 형태의 장르 배열
moods: string             // JSON 문자열 형태의 감정 배열
rating: string            // 평점 (1-5)
isPrivate: string         // 비공개 여부 ("true" or "false")
images: File[]            // 이미지 파일 배열 (선택)
```

**유효성 검사**
- 장르: DREAM_GENRES 상수에 정의된 id값만 허용
- 감정: DREAM_MOODS 상수에 정의된 id값만 허용
- 평점: 1-5 사이의 숫자
- 내용: 비어있지 않은 문자열

#### Response

**성공 시 (201 Created)**
```json
{
  "success": true,
  "postId": "string"
}
```

#### Error Responses

**인증 오류 (401 Unauthorized)**
```json
{
  "error": "인증되지 않은 사용자입니다."
}
```

**유효성 검사 실패 (400 Bad Request)**
```json
{
  "error": "유효하지 않은 장르 또는 느낌입니다."
}
// or
{
  "error": "유효하지 않은 별점입니다."
}
// or
{
  "error": "내용을 입력해주세요."
}
```

**서버 에러 (500 Internal Server Error)**
```json
{
  "error": "게시글 생성 중 오류가 발생했습니다."
}
```

#### 이미지 처리 사양
- 최대 크기: 1280x1280 픽셀
- 포맷: JPEG
- 품질: 80%
- 저장 경로: `post-images/{postId}-{index}-compressed.jpg`

#### 데이터베이스 저장 정보
```json
{
  "postId": "string",
  "title": "string",
  "content": "string",
  "createdAt": "Timestamp",
  "updatedAt": "Timestamp",
  "authorId": "string",
  "authorName": "string",
  "imageUrls": ["string"],
  "isPrivate": "boolean",
  "sparkCount": 0,
  "comments": [],
  "dreamGenres": ["string"],
  "dreamMoods": ["string"],
  "dreamRating": "number",
  "isDeleted": false
}
```

### 4.2. 사용자별 게시글 목록 조회

**엔드포인트:** `/api/post/read/[userId]`

**메서드:** `GET`

**설명**  
특정 사용자의 게시글 목록을 페이지네이션하여 조회하는 엔드포인트입니다. 인증된 사용자는 자신의 비공개 게시글도 함께 조회할 수 있습니다.

#### Request

**Headers**
```
Authorization: Bearer {firebase_id_token}  (선택)
```

**Query Parameters**
```
cursor: string    // 마지막으로 조회된 게시글 ID (선택)
limit: number     // 페이지당 게시글 수 (기본값: 10)
```

**Path Parameters**
```
userId: string    // 조회할 사용자의 ID
```

#### Response

**성공 시 (200 OK)**
```json
{
  "posts": [
    {
      "id": "string",
      "title": "string",
      "content": "string",
      "createdAt": "ISO 8601 string",
      "updatedAt": "ISO 8601 string",
      "authorId": "string",
      "authorName": "string",
      "imageUrls": ["string"],
      "isPrivate": "boolean",
      "sparkCount": "number",
      "comments": [],
      "dreamGenres": ["string"],
      "dreamMoods": ["string"],
      "dreamRating": "number"
    }
  ],
  "nextCursor": "string",    // 다음 페이지 조회를 위한 커서
  "hasMore": "boolean"       // 추가 데이터 존재 여부
}
```

#### Error Responses

**잘못된 커서 (400 Bad Request)**
```json
{
  "error": "유효하지 않은 커서입니다."
}
```

**서버 에러 (500 Internal Server Error)**
```json
{
  "error": "게시글을 불러오는 중 오류가 발생했습니다."
}
```

#### 필터링 조건
- `isDeleted === false` 혹은 `isPrivate === false`인 게시글만 조회
- 비인증 사용자: 공개 게시글만 조회 가능
- 인증 사용자: 자신의 게시글인 경우 비공개 게시글도 조회 가능

#### 정렬 기준
- 생성일시 기준 내림차순 (최신순)

### 4.3. 게시글 검색

**엔드포인트:** `/api/post/search`

**메서드:** `GET`

**설명**  
Algolia를 사용하여 게시글을 검색하는 엔드포인트입니다. 키워드 검색과 함께 장르, 감정 필터링을 지원합니다.

#### Request

**Query Parameters**
```
q: string        // 검색어 (선택, 기본값: "")
genre: string    // 장르 필터 (선택)
mood: string     // 감정 필터 (선택)
page: number     // 페이지 번호 (선택, 기본값: 0)
limit: number    // 페이지당 결과 수 (선택, 기본값: 10)
```

#### Response

**성공 시 (200 OK)**
```json
{
  "posts": [
    {
      "id": "string",
      "title": "string",
      "content": "string",
      "authorId": "string",
      "authorName": "string",
      "imageUrls": ["string"],
      "dreamGenres": ["string"],
      "dreamMoods": ["string"],
      "dreamRating": "number",
      "sparkCount": "number",
      "createdAt": "timestamp",
      "updatedAt": "timestamp",
      "isDeleted": "boolean",
      "isPrivate": "boolean",
      "postId": "string",
      "comments": ["object"],
      "commentCount": "number",
      "lastmodified": "timestamp"
    }
  ],
  "totalPages": "number",
  "totalHits": "number"
}
```

#### Error Response

**서버 에러 (500 Internal Server Error)**
```json
{
  "error": "검색 중 오류가 발생했습니다."
}
```

#### 필터링 조건
- 기본 필터:
  - `isDeleted === false`
  - `isPrivate === false`
- 선택적 필터:
  - 장르 (`dreamGenres`)
  - 감정 (`dreamMoods`)

#### 검색 결과 포함 필드
- 게시글 기본 정보 (ID, 제목, 내용 등)
- 작성자 정보
- 이미지 URL
- 장르 및 감정 태그
- 평점 및 반응 수
- 댓글 정보
- 타임스탬프
