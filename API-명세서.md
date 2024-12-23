# API 명세서

## 목차
- [계정 (Account)](#계정-account)
- [인증 (Auth)](#인증-auth)
- [댓글 (Comment)](#댓글-comment)
- [회원가입 (Join)](#회원가입-join)
- [게시물 (Post)](#게시물-post)
- [기타 기능](#기타-기능)

## 계정 (Account)

### 아바타 관리
#### 아바타 업로드
- **Endpoint**: `/api/account/avatar`
- **Method**: `POST`
- **Timeout**: 60초
- **Description**: 사용자 프로필 이미지를 업로드하고 Firebase Storage에 저장합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN}
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "image": "data:image/jpeg;base64,...", // Base64로 인코딩된 이미지
    "uid": "string"                        // 사용자 ID
  }
  ```

- **제한 사항**
  - 최대 파일 크기: 10MB
  - 지원 형식: JPEG, PNG 등 이미지 형식
  - 이미지는 800x800 크기로 리사이징됨
  - JPEG 포맷으로 변환되어 저장 (품질: 80%)

##### Response
- **Success (200 OK)**
  ```json
  {
    "fileName": "string",  // UUID로 생성된 파일명 (확장자 제외)
    "url": "string"        // Firebase Storage 다운로드 URL
  }
  ```

- **Errors**
  - `401 Unauthorized`: 유효하지 않은 인증 토큰
    ```json
    {
      "error": "Invalid token"
    }
    ```
  
  - `413 Payload Too Large`: 파일 크기 초과
    ```json
    {
      "error": "File too large"
    }
    ```
  
  - `500 Internal Server Error`: 서버 오류
    ```json
    {
      "error": "Upload failed"
    }
    ```

##### 처리 과정
1. 파일 크기 검증 (10MB 제한)
2. 사용자 인증 토큰 검증
3. Base64 이미지 디코딩
4. 이미지 처리 (리사이징, 압축)
5. Firebase Storage 업로드
6. 다운로드 URL 생성 및 반환

#### 특정 사용자 아바타 조회
- **Endpoint**: `/api/account/avatar/[userId]`
- **Method**: `GET`

### 팔로우 관리
#### 팔로우/언팔로우 처리
- **Endpoint**: `/api/account/follow/[userId]`
- **Method**: `GET`
- **Description**: 특정 사용자를 팔로우/언팔로우하고 현재 상태를 반환합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN}
  ```

- **Path Parameters**
  - `userId`: 팔로우/언팔로우할 대상 사용자의 ID

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true,
    "isFollowing": boolean,     // 팔로우 상태 (true: 팔로우됨, false: 언팔로우됨)
    "followersCount": number    // 대상 사용자의 업데이트된 팔로워 수
  }
  ```

- **Errors**
  - `400 Bad Request`: 잘못된 요청
    ```json
    {
      "error": "자기 자신을 팔로우할 수 없습니다."
    }
    ```
  
  - `401 Unauthorized`: 인증되지 않은 사용자
    ```json
    {
      "error": "인증되지 않은 사용자입니다."
    }
    ```
  
  - `404 Not Found`: 사용자를 찾을 수 없음
    ```json
    {
      "error": "사용자를 찾을 수 없습니다."
    }
    ```
    또는
    ```json
    {
      "error": "사용자 정보를 찾을 수 없습니다."
    }
    ```
  
  - `500 Internal Server Error`: 서버 오류
    ```json
    {
      "error": "팔로우를 토글하는 중 오류가 발생했습니다."
    }
    ```

##### 처리 과정
1. 사용자 인증 토큰 검증
2. 대상 사용자 ID로 사용자 정보 조회
3. 자기 자신 팔로우 시도 여부 확인
4. 현재 팔로우 상태 확인
5. Firestore 데이터베이스에서 팔로워/팔로잉 정보 업데이트
   - 팔로워 배열 업데이트
   - 팔로워 카운트 업데이트
   - 팔로잉 배열 업데이트
   - 팔로잉 카운트 업데이트
6. 업데이트된 상태 반환

#### 팔로워/팔로잉 조회
- **Endpoint**: `/api/account/follow/[userId]`
- **Method**: `GET`
- **Description**: 특정 사용자의 팔로워 또는 팔로잉 목록을 조회합니다. 요약 정보 또는 상세 목록을 페이지네이션과 함께 제공합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN} (선택적)
  ```

- **Path Parameters**
  - `userId`: 조회할 사용자의 ID

- **Query Parameters**
  - `summary`: (boolean) 요약 정보만 반환할지 여부
  - `page`: (number) 페이지 번호 (기본값: 1)
  - `limit`: (number) 페이지당 항목 수 (기본값: 20)
  - `type`: (string) 조회 유형 ('followers' 또는 'following')

##### Response

###### 1. 요약 정보 (summary=true)
```json
{
  "followersCount": number,    // 전체 팔로워 수
  "followingCount": number,    // 전체 팔로잉 수
  "isFollowing": boolean      // 현재 사용자의 팔로우 여부
}
```

###### 2. 팔로워 목록 (type=followers)
```json
{
  "followers": [
    {
      "uid": "string",
      "userName": "string",
      "userId": "string",
      "profileImageUrl": "string",
      "isFollowing": boolean,
      "isMyself": boolean
    }
  ],
  "followersCount": number,
  "currentPage": number,
  "nextPage": number,
  "totalPages": number,
  "hasMore": boolean,
  "isFollowing": boolean
}
```

###### 3. 팔로잉 목록 (type=following)
```json
{
  "following": [
    {
      "uid": "string",
      "userName": "string",
      "userId": "string",
      "profileImageUrl": "string",
      "isFollowing": boolean,
      "isMyself": boolean
    }
  ],
  "followingCount": number,
  "currentPage": number,
  "nextPage": number,
  "totalPages": number,
  "hasMore": boolean,
  "isFollowing": boolean
}
```

###### 4. 전체 목록 (type 파라미터 없음)
```json
{
  "followers": [...],         // 팔로워 목록
  "following": [...],         // 팔로잉 목록
  "followersCount": number,
  "followingCount": number,
  "currentPage": number,
  "nextPage": number,
  "totalPages": number,
  "hasMore": {
    "followers": boolean,
    "following": boolean
  },
  "isFollowing": boolean
}
```

- **Errors**
  - `404 Not Found`: 사용자를 찾을 수 없음
    ```json
    {
      "error": "사용자를 찾을 수 없습니다."
    }
    ```
  
  - `500 Internal Server Error`: 서버 오류
    ```json
    {
      "error": "팔로워/팔로잉 정보를 불러오는 중 오류가 발생했습니다."
    }
    ```

##### 처리 과정
1. userId로 대상 사용자의 UID 조회
2. 현재 로그인한 사용자 정보 확인 (선택적)
3. 대상 사용자의 팔로워/팔로잉 목록 조회
4. 요청된 타입에 따라 데이터 필터링
5. 페이지네이션 적용
6. 각 사용자의 상세 정보 조회 및 가공
7. 응답 데이터 구성 및 반환

### 계정 설정
#### 계정 정보 수정
- **Endpoint**: `/api/account/modify`
- **Method**: `PUT`
- **Description**: 사용자의 프로필 정보를 수정합니다. 프로필 이미지 업로드, 기본 정보 수정, 계정 공개 설정 등을 처리합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN}
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "userId": "string",           // (필수) 사용자 ID
    "userName": "string",         // (필수) 사용자 이름
    "year": number,              // (선택) 생년
    "month": number,             // (선택) 생월
    "day": number,               // (선택) 생일
    "profileImage": "string",     // (선택) Base64 인코딩된 이미지
    "bio": "string",             // (선택) 자기소개
    "isPrivate": boolean         // (선택) 계정 공개 여부
  }
  ```

##### Validations
1. 필수 필드
   - userId와 userName은 필수값입니다.
   
2. 나이 제한
   - 생년월일 입력 시 만 14세 이상이어야 합니다.
   
3. 아이디 중복 검사
   - userId 변경 시 기존에 사용 중인 아이디인지 확인합니다.

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true,
    "message": "프로필이 성공적으로 수정되었습니다.",
    "data": {
      "userId": "string",
      "userName": "string",
      "birthDate": "Date",
      "profileImageFileName": "string",
      "profileImageUrl": "string",
      "bio": "string",
      "isPrivate": boolean,
      "updatedAt": "Date"
    }
  }
  ```

- **Errors**
  - `400 Bad Request`
    ```json
    {
      "success": false,
      "message": "필수 정보가 누락되었습니다."
    }
    ```
    또는
    ```json
    {
      "success": false,
      "message": "만 14세 이상부터 가입 가능합니다."
    }
    ```
    또는
    ```json
    {
      "success": false,
      "message": "이미 사용 중인 아이디입니다."
    }
    ```

  - `401 Unauthorized`
    ```json
    {
      "success": false,
      "message": "인증되지 않은 사용자입니다."
    }
    ```

  - `404 Not Found`
    ```json
    {
      "success": false,
      "message": "사용자를 찾을 수 없습니다."
    }
    ```

  - `500 Internal Server Error`
    ```json
    {
      "success": false,
      "message": "프로필 수정 중 오류가 발생했습니다.",
      "error": "string"
    }
    ```

##### 처리 과정
1. 사용자 인증 확인
2. 요청 데이터 유효성 검사
   - 필수 필드 확인
   - 생년월일 및 나이 제한 확인
3. 현재 사용자 정보 조회
4. userId 변경 시 중복 확인
5. 프로필 이미지 처리
   - 기존 이미지 삭제 (있는 경우)
   - 새 이미지 업로드
6. 사용자 정보 업데이트
7. 업데이트된 정보 반환

#### 테마 설정
- **Endpoint**: `/api/account/theme`
- **Method**: `PUT`
- **Description**: 사용자의 애플리케이션 테마 설정을 변경합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN}
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "theme": "string"  // "deviceMode", "light", "dark" 중 하나
  }
  ```

##### Validations
- 테마는 다음 값들 중 하나여야 합니다:
  - `deviceMode`: 시스템 설정 따르기
  - `light`: 라이트 모드
  - `dark`: 다크 모드

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true,
    "message": "테마가 성공적으로 수정되었습니다.",
    "data": {
      "theme": "string"
    }
  }
  ```

- **Errors**
  - `400 Bad Request`: 유효하지 않은 테마
    ```json
    {
      "success": false,
      "message": "유효하지 않은 테마입니다."
    }
    ```
  
  - `401 Unauthorized`: 인증되지 않은 사용자
    ```json
    {
      "success": false,
      "message": "인증되지 않은 사용자입니다."
    }
    ```
  
  - `404 Not Found`: 사용자를 찾을 수 없음
    ```json
    {
      "success": false,
      "message": "사용자를 찾을 수 없습니다."
    }
    ```
  
  - `500 Internal Server Error`: 서버 오류
    ```json
    {
      "success": false,
      "message": "테마 수정 중 오류가 발생했습니다.",
      "error": "string"
    }
    ```

##### 처리 과정
1. 사용자 인증 확인
2. 테마 값 유효성 검사
3. 사용자 문서 조회
4. 테마 설정 업데이트
5. 업데이트된 설정 반환

## 인증 (Auth)

### 이메일 관리
#### 이메일 중복 확인
- **Endpoint**: `/api/auth/check-email`
- **Method**: `POST`
- **Description**: 입력된 이메일이 이미 사용 중인지 확인합니다.

##### Request
- **Headers**
  ```
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "email": "string"  // 확인할 이메일 주소
  }
  ```

##### Response
- **Success (200 OK)**
  ```json
  {
    "exists": boolean  // true: 이미 사용 중, false: 사용 가능
  }
  ```

- **Errors**
  - `400 Bad Request`: 이메일 누락 또는 잘못된 요청
    ```json
    {
      "error": "이메일이 필요합니다."
    }
    ```
    또는
    ```json
    {
      "error": "잘못된 요청입니다."
    }
    ```
  
  - `500 Internal Server Error`: 서버 오류
    ```json
    {
      "error": "이메일 확인 중 오류가 발생했습니다."
    }
    ```

##### 처리 과정
1. 요청 본문의 이메일 필드 확인
2. Firestore에서 해당 이메일로 등록된 사용자 검색
3. 검색 결과에 따른 존재 여부 반환

#### 이메일 인증 확인
- **Endpoint**: `/api/auth/check-email-verification`
- **Description**: 이메일 인증 코드를 확인하고 인증 상태를 확인하는 API입니다.

##### 1. 인증 코드 확인
- **Method**: `PUT`

###### Request
- **Headers**
  ```
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "email": "string",  // 인증할 이메일 주소
    "code": "string"    // 인증 코드
  }
  ```

###### Response
- **Success (200 OK)**
  ```json
  {
    "success": true
  }
  ```

- **Errors**
  - `400 Bad Request`
    ```json
    {
      "error": "유효하지 않은 인증 코드입니다."
    }
    ```
    또는
    ```json
    {
      "error": "만료된 인증 코드입니다."
    }
    ```
    또는
    ```json
    {
      "error": "최대 시도 횟수를 초과했습니다."
    }
    ```
    또는
    ```json
    {
      "error": "잘못된 인증 코드입니다."
    }
    ```
  
  - `500 Internal Server Error`
    ```json
    {
      "error": "인증 코드 확인 중 오류가 발생했습니다."
    }
    ```

###### 제한 사항
- 최대 시도 횟수: 5회
- 인증 코드 만료 시간 적용

##### 2. 인증 상태 확인
- **Method**: `POST`

###### Request
- **Headers**
  ```
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "email": "string"  // 확인할 이메일 주소
  }
  ```

###### Response
- **Success (200 OK)**  
  인증된 경우:
  ```json
  {
    "verified": true,
    "email": "string",
    "verifiedAt": "Date"
  }
  ```
  미인증된 경우:
  ```json
  {
    "verified": false
  }
  ```

- **Errors**
  - `400 Bad Request`
    ```json
    {
      "error": "이메일 정보가 필요합니다."
    }
    ```
  
  - `500 Internal Server Error`
    ```json
    {
      "error": "인증 상태 확인 중 오류가 발생했습니다."
    }
    ```

###### 제한 사항
- 인증 유효 기간: 24시간
- 24시간 이후에는 재인증 필요

### 이메일 인증 관련 API

#### 1. 인증 메일 발송
- **Endpoint**: `/api/auth/send-email-verification`
- **Method**: `POST`
- **Description**: 이메일 인증을 위한 6자리 인증 코드를 생성하고 발송합니다.

##### Request
- **Headers**
  ```
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "email": "string"  // 인증할 이메일 주소
  }
  ```

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true
  }
  ```

- **Errors**
  - `400 Bad Request`: 잘못된 이메일 형식
    ```json
    {
      "error": "유효하지 않은 이메일입니다."
    }
    ```
  
  - `429 Too Many Requests`: 과도한 요청
    ```json
    {
      "error": "잠시 후 다시 시도해주세요."
    }
    ```
  
  - `500 Internal Server Error`: 서버 오류
    ```json
    {
      "error": "인증 코드 생성 중 오류가 발생했습니다."
    }
    ```

##### 제한 사항
- 이메일 재발송 제한: 1분
- 인증 코드 유효 기간: 10분
- 인증 코드 형식: 6자리 숫자

#### 2. 인증 코드 검증
- **Endpoint**: `/api/auth/send-email-verification`
- **Method**: `PUT`
- **Description**: 발송된 인증 코드의 유효성을 검증합니다.

##### Request
- **Headers**
  ```
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "email": "string",  // 인증 이메일
    "code": "string"    // 6자리 인증 코드
  }
  ```

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true
  }
  ```

- **Errors**
  동일한 에러 형식이 이전 API들과 공유됨

##### 제한 사항
- 최대 시도 횟수: 5회
- 코드 만료 시간: 10분

#### 3. 이메일 주소 업데이트
- **Endpoint**: `/api/auth/update-email`
- **Method**: `PUT`
- **Description**: 인증된 새 이메일 주소로 사용자의 이메일을 업데이트합니다.

##### Request
- **Headers**
  ```
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "email": "string",  // 새 이메일 주소
    "code": "string",   // 인증 코드
    "uid": "string"     // 사용자 UID
  }
  ```

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true
  }
  ```

- **Errors**
  - `400 Bad Request`
    ```json
    {
      "error": "이미 사용 중인 이메일입니다."
    }
    ```
  
  - `404 Not Found`
    ```json
    {
      "error": "사용자를 찾을 수 없습니다."
    }
    ```
  
  - `500 Internal Server Error`
    ```json
    {
      "error": "이메일 변경 중 오류가 발생했습니다."
    }
    ```

##### 처리 과정
1. 인증 코드 유효성 검증
2. 이메일 중복 확인
3. Firebase Auth 이메일 업데이트
4. 인증 상태 업데이트

#### 이메일 주소 업데이트
- **Endpoint**: `/api/auth/update-email`
- **Method**: `PUT`
- **Description**: 사용자의 이메일 주소를 새로운 주소로 변경합니다. 이메일 인증이 필요합니다.

##### Request
- **Body**
  ```json
  {
    "email": "string",  // 새 이메일 주소
    "code": "string",   // 이메일 인증 코드
    "uid": "string"     // 사용자 UID
  }
  ```

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true
  }
  ```

- **Errors**
  - `400 Bad Request`: 인증 코드 관련 오류
    ```json
    {
      "error": "유효하지 않은 인증 코드입니다."
    }
    ```
    또는
    ```json
    {
      "error": "만료된 인증 코드입니다."
    }
    ```
    또는
    ```json
    {
      "error": "최대 시도 횟수를 초과했습니다."
    }
    ```
    또는
    ```json
    {
      "error": "잘못된 인증 코드입니다."
    }
    ```
    또는
    ```json
    {
      "error": "이미 사용 중인 이메일입니다."
    }
    ```

  - `404 Not Found`
    ```json
    {
      "error": "사용자를 찾을 수 없습니다."
    }
    ```

  - `500 Internal Server Error`
    ```json
    {
      "error": "이메일 변경 중 오류가 발생했습니다."
    }
    ```

##### 인증 코드 제한사항
- 최대 시도 횟수: 5회
- 유효 기간 존재
- 인증 후 emailVerified 자동 설정

##### 처리 과정
1. 인증 코드 유효성 검증
   - 만료 여부 확인
   - 시도 횟수 확인
   - 코드 일치 여부 확인

2. 이메일 중복 검사
   - Firebase Auth에서 중복 확인

3. 이메일 업데이트
   - Firebase Auth 사용자 정보 업데이트
   - 이메일 인증 상태 설정

4. 인증 코드 상태 업데이트
   - verified 플래그 설정
   - 인증 시간 기록

#### 이메일 인증 상태 관리
- **Endpoint**: `/api/auth/verify-email`
- **Description**: 이메일 인증 상태를 관리하고 조회하는 API입니다.

##### 1. 인증 상태 저장
- **Method**: `POST`

###### Request
- **Headers**
  ```
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "email": "string",    // 인증할 이메일
    "status": boolean     // 인증 상태
  }
  ```

###### Response
- **Success (200 OK)**
  ```json
  {
    "success": true
  }
  ```
  쿠키 설정:
  ```
  emailVerification={"email":"string","verified":boolean,"timestamp":number}; 
  Max-Age=300; Path=/
  ```

- **Errors**
  - `500 Internal Server Error`
    ```json
    {
      "error": "string"
    }
    ```

##### 2. 인증 상태 조회
- **Method**: `GET`

###### Response
- **Success (200 OK)**  
  인증 정보가 있는 경우:
  ```json
  {
    "email": "string",
    "verified": boolean,
    "timestamp": number
  }
  ```
  인증 정보가 없는 경우:
  ```json
  {
    "verified": false
  }
  ```

- **Errors**
  - `500 Internal Server Error`
    ```json
    {
      "error": "string"
    }
    ```

###### 제한 사항
- 인증 상태 유효 기간: 5분

#### 회원 탈퇴
- **Endpoint**: `/api/auth/withdraw`
- **Method**: `DELETE`
- **Description**: 사용자 계정을 삭제하고 관련된 모든 데이터를 정리합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN}
  ```

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true
  }
  ```

- **Errors**
  - `401 Unauthorized`: 인증 오류
    ```json
    {
      "error": "인증 토큰이 필요합니다."
    }
    ```
    또는
    ```json
    {
      "error": "인증되지 않은 사용자입니다."
    }
    ```
  
  - `404 Not Found`
    ```json
    {
      "error": "존재하지 않는 사용자입니다."
    }
    ```
  
  - `500 Internal Server Error`
    ```json
    {
      "error": "회원 탈퇴 처리 중 오류가 발생했습니다."
    }
    ```

##### 데이터 처리 과정
1. 사용자 인증 검증
2. Firestore 데이터 정리
   - 사용자의 게시글 소프트 삭제 (isDeleted 플래그 설정)
   - 게시글에 삭제 시간 기록
   - 사용자 문서 완전 삭제
3. Firebase Authentication에서 사용자 삭제

##### 보안 고려사항
- 유효한 인증 토큰 필수
- 트랜잭션 처리로 데이터 일관성 유지
- 소프트 삭제를 통한 데이터 복구 가능성 유지

### 로그인/로그아웃
#### 로그인 세션 생성
- **Endpoint**: `/api/auth/login`
- **Method**: `POST`
- **Description**: Firebase ID 토큰을 사용하여 세션 쿠키를 생성하고 설정합니다.

##### Request
- **Headers**
  ```
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "idToken": "string"  // Firebase 인증 ID 토큰
  }
  ```

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true
  }
  ```
  Set-Cookie 헤더에 세션 쿠키가 포함됩니다:
  ```
  auth_token=<session_cookie>; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=604800
  ```

- **Errors**
  - `401 Unauthorized`: 세션 생성 실패
    ```json
    {
      "error": "Failed to create session"
    }
    ```

##### 쿠키 설정
- **Name**: `auth_token`
- **Options**:
  - `httpOnly`: true (JavaScript에서 접근 불가)
  - `secure`: true (프로덕션 환경에서만)
  - `sameSite`: "lax" (CSRF 보호)
  - `maxAge`: 604800 (7일)
  - `path`: "/"

##### 보안 설정
1. 세션 유효 기간: 7일
2. HttpOnly 플래그로 XSS 공격 방지
3. Secure 플래그로 HTTPS 통신 강제 (프로덕션)
4. SameSite 설정으로 CSRF 공격 방지

##### 처리 과정
1. ID 토큰 유효성 검증
2. Firebase Admin SDK로 세션 쿠키 생성
3. 응답 헤더에 쿠키 설정
4. 성공 응답 반환

#### 로그아웃
- **Endpoint**: `/api/auth/logout`
- **Method**: `POST`
- **Description**: 사용자의 인증 세션을 종료하고 인증 쿠키를 삭제합니다.

##### Request
- 요청 본문이 필요하지 않습니다.

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true
  }
  ```
  기존의 `auth_token` 쿠키가 삭제됩니다.

- **Errors**
  - `500 Internal Server Error`: 서버 오류
    ```json
    {
      "error": "Internal Server Error"
    }
    ```

##### 처리 과정
1. `auth_token` 쿠키 삭제
2. 성공 응답 반환

##### 보안 고려사항
- 세션 쿠키가 즉시 무효화됨
- 클라이언트 측에서도 관련 인증 상태 초기화 필요

### 비밀번호 관리
#### 비밀번호 재설정
- **Endpoint**: `/api/auth/reset-password`
- **Method**: `PUT`
- **Description**: 인증 코드를 확인하고 새로운 비밀번호로 변경합니다.

##### Request
- **Headers**
  ```
  Content-Type: application/json
  ```

- **Body**
  ```json
  {
    "email": "string",     // 사용자 이메일
    "code": "string",      // 인증 코드
    "newPassword": "string" // 새로운 비밀번호
  }
  ```

##### 비밀번호 요구사항
- 길이: 6자 이상 4096자 이하
- 포함해야 할 문자:
  - 대문자 (A-Z)
  - 소문자 (a-z)
  - 숫자 (0-9)
  - 특수문자 (!@#$%^&*(),.?":{}|<>)

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true,
    "message": "비밀번호가 성공적으로 변경되었습니다."
  }
  ```

- **Errors**
  - `400 Bad Request`: 유효성 검사 실패
    ```json
    {
      "error": "비밀번호는 최소 8자 이상이며, 문자와 숫자를 포함해야 합니다."
    }
    ```
    또는
    ```json
    {
      "error": "유효하지 않은 인증 코드입니다."
    }
    ```
    또는
    ```json
    {
      "error": "만료된 인증 코드입니다."
    }
    ```
    또는
    ```json
    {
      "error": "최대 시도 횟수를 초과했습니다."
    }
    ```
    또는
    ```json
    {
      "error": "잘못된 인증 코드입니다."
    }
    ```
    또는
    ```json
    {
      "error": "유효하지 않은 비밀번호 형식입니다."
    }
    ```
  
  - `500 Internal Server Error`: 서버 오류
    ```json
    {
      "error": "비밀번호 재설정 중 오류가 발생했습니다."
    }
    ```

##### 제한 사항
- 인증 코드 시도 횟수: 최대 5회
- 인증 코드 만료 시간 적용

##### 처리 과정
1. 새로운 비밀번호 유효성 검사
2. 인증 코드 확인
   - 만료 여부 확인
   - 시도 횟수 확인
   - 코드 일치 여부 확인
3. Firebase Auth에서 사용자 조회
4. 비밀번호 업데이트
5. 인증 코드를 사용 완료로 표시

### 기타 인증

#### 회원 탈퇴
- **Endpoint**: `/api/auth/withdraw`
- **Method**: `DELETE`

## 댓글 (Comment)

### 댓글 생성
- **Endpoint**: `/api/comment/create/[postId]`
- **Method**: `POST`

### 댓글 삭제
- **Endpoint**: `/api/comment/delete/[postId]`
- **Method**: `DELETE`

#### 댓글 조회
- **Endpoint**: `/api/comment/read/[postId]`
- **Method**: `GET`
- **Description**: 특정 게시글의 댓글 목록을 조회합니다. 사용자의 권한에 따라 비공개 댓글의 표시 여부가 결정됩니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN} (선택적)
  ```

- **URL Parameters**
  - `postId`: 조회할 게시글의 ID

##### Response
- **Success (200 OK)**
  ```json
  {
    "success": true,
    "comments": [
      {
        "commentId": "string",
        "authorUid": "string",
        "authorName": "string",
        "authorId": "string",
        "content": "string",
        "isPrivate": boolean,
        "isDreamInterpretation": boolean,
        "createdAt": "timestamp",
        "isDeleted": boolean,
        "isModifiable": boolean,    // 현재 사용자가 수정 가능한지 여부
        "isHidden": boolean        // 비공개 댓글인 경우 true
      }
    ]
  }
  ```

- **Errors**
  - `403 Forbidden`: 접근 권한 없음
    ```json
    {
      "error": "접근 권한이 없습니다."
    }
    ```

  - `404 Not Found`: 게시글 없음
    ```json
    {
      "error": "존재하지 않는 게시글입니다."
    }
    ```
    또는
    ```json
    {
      "error": "삭제된 게시글입니다."
    }
    ```

  - `500 Internal Server Error`
    ```json
    {
      "error": "댓글을 불러오는 중 오류가 발생했습니다."
    }
    ```

##### 댓글 표시 규칙
1. 일반 댓글
   - 모든 사용자에게 공개

2. 비공개 댓글
   - 댓글 작성자에게 전체 내용 표시
   - 게시글 작성자에게 전체 내용 표시
   - 다른 사용자에게는 "비공개 댓글입니다." 표시

3. 삭제된 댓글
   - 조회 결과에서 제외

##### 권한 체크
1. 게시글 접근 권한
   - 비공개 게시글은 작성자만 접근 가능
   - 삭제된 게시글은 접근 불가

2. 댓글 수정 권한 표시
   - 댓글 작성자인 경우 isModifiable = true
   - 그 외의 경우 isModifiable = false

##### 처리 과정
1. 사용자 인증 확인 (선택적)
2. 게시글 존재 및 접근 권한 확인
3. 댓글 목록 필터링 (삭제된 댓글 제외)
4. 각 댓글 작성자 정보 조회
5. 권한에 따른 댓글 내용 가공
6. 정렬된 댓글 목록 반환

## 회원가입 (Join)

### 회원가입
- **Endpoint**: `/api/join`
- **Method**: `POST`

### 사용자 ID 중복 확인
- **Endpoint**: `/api/join/check-userid`
- **Method**: `POST`

## 게시물 (Post)

### 게시물 기본 관리
#### 게시물 생성
- **Endpoint**: `/api/post/create`
- **Method**: `POST`

#### 게시물 삭제
- **Endpoint**: `/api/post/delete/[postId]`
- **Method**: `DELETE`

#### 게시물 수정
- **Endpoint**: `/api/post/update/[postId]`
- **Method**: `PATCH`

### 게시물 조회
#### 피드 조회
- **Endpoint**: `/api/post/feeds`
- **Method**: `GET`
- **Description**: 사용자 맞춤형 피드를 제공합니다. 점수 기반 정렬과 커서 기반 페이지네이션을 지원합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN}
  ```

- **Query Parameters**
  - `cursor`: (선택) 다음 페이지 시작점
  - `limit`: (선택) 페이지당 항목 수 (기본값: 20)

##### Response
- **Success (200 OK)**
  ```json
  {
    "posts": [
      {
        "id": "string",
        "objectID": "string",
        "title": "string",
        "content": "string",
        "authorUid": "string",
        "authorId": "string",
        "authorName": "string",
        "profileImageUrl": "string",
        "createdAt": "string",
        "sparkCount": number,
        "commentsCount": number,
        "dreamGenres": string[],
        "dreamMoods": string[],
        "imageUrls": string[],
        "spark": string[],
        "score": number,
        "hasUserSparked": boolean,
        "isTomong": boolean,
        "tomongSelected": number,
        "isMyself": boolean,
        "isPrivate": boolean
      }
    ],
    "pagination": {
      "nextCursor": "string",
      "hasMore": boolean
    }
  }
  ```

- **Errors**
  - `400 Bad Request`
    ```json
    {
      "error": "유효하지 않은 cursor입니다."
    }
    ```

  - `401 Unauthorized`
    ```json
    {
      "error": "인증되지 않은 사용자입니다."
    }
    ```

  - `500 Internal Server Error`
    ```json
    {
      "error": "게시글을 불러오는 중 오류가 발생했습니다."
    }
    ```

##### 점수 계산 시스템
1. 기본 점수 구성
   - 팔로우 점수: 팔로우한 사용자의 게시글 +30점
   - 상호작용 점수: (좋아요 수 + 댓글 수) / 2, 최대 30점
   - 장르 매칭 점수: 사용자 관심 장르 매칭, 최대 25점
   - 시간 신선도 점수: 최대 15점
     - 24시간 이내: 높은 가중치
     - 72시간 이내: 중간 가중치
     - 그 이후: 감소하는 가중치

2. 페널티 시스템
   - 신고 페널티: 신고 횟수 * 40점 차감 (2회 이상 신고된 경우)

##### 피드 필터링
1. 공개 게시물
   - 모든 사용자의 공개 게시물 포함

2. 비공개 게시물
   - 자신의 비공개 게시물만 포함

##### 페이지네이션
- 커서 기반 페이지네이션 사용
- 날짜 기준 정렬 후 점수 기준 재정렬
- 페이지당 기본 20개 항목

##### 처리 과정
1. 사용자 인증 확인
2. 팔로잉 목록 및 관심사 통계 조회
3. 공개/비공개 게시물 쿼리 실행
4. 작성자 정보 일괄 조회
5. 게시물별 점수 계산
6. 최종 정렬 및 페이지네이션 적용

#### 특정 사용자 게시물 조회
- **Endpoint**: `/api/post/read/[userId]`
- **Method**: `GET`

### 게시글 검색 API

#### 1. 게시글 검색
- **Endpoint**: `/api/post/search`
- **Method**: `GET`
- **Description**: Algolia를 사용하여 게시글을 검색하고 필터링합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN} (선택적)
  ```

- **Query Parameters**
  - `q`: (string) 검색어
  - `genre`: (string) 필터링할 장르
  - `mood`: (string) 필터링할 분위기
  - `page`: (number) 페이지 번호 (기본값: 0)
  - `limit`: (number) 페이지당 항목 수 (기본값: 10)

##### Response
- **Success (200 OK)**
  ```json
  {
    "posts": [
      {
        "id": "string",
        "title": "string",
        "content": "string",
        "authorUid": "string",
        "authorId": "string",
        "authorName": "string",
        "profileImageUrl": "string",
        "imageUrls": ["string"],
        "dreamGenres": ["string"],
        "dreamMoods": ["string"],
        "dreamRating": number,
        "spark": [],
        "sparkCount": number,
        "hasUserSparked": boolean,
        "createdAt": "string",
        "updatedAt": "string",
        "isDeleted": boolean,
        "isPrivate": boolean,
        "isMyself": boolean,
        "postId": "string",
        "commentsCount": number,
        "lastmodified": "string"
      }
    ],
    "totalPages": number,
    "totalHits": number
  }
  ```

- **Errors**
  - `500 Internal Server Error`
    ```json
    {
      "error": "검색 중 오류가 발생했습니다."
    }
    ```

##### 검색 필터
1. 기본 필터
   - 삭제되지 않은 게시글
   - 공개 게시글만

2. 추가 필터 (선택적)
   - 장르 기반 필터링
   - 분위기 기반 필터링

#### 2. 단일 게시글 조회
- **Endpoint**: `/api/post/search/[postId]`
- **Method**: `GET`
- **Description**: 특정 게시글의 상세 정보를 조회합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN} (선택적)
  ```

- **URL Parameters**
  - `postId`: 조회할 게시글의 ID

##### Response
- **Success (200 OK)**
  ```json
  {
    "post": {
      "id": "string",
      "title": "string",
      "content": "string",
      "createdAt": "string",
      "updatedAt": "string",
      "authorUid": "string",
      "authorId": "string",
      "authorName": "string",
      "isMyself": boolean,
      "isTomong": boolean,
      "tomong": "object",
      "imageUrls": ["string"],
      "isPrivate": boolean,
      "hasUserSparked": boolean,
      "sparkCount": number,
      "comments": [],
      "commentsCount": number,
      "dreamGenres": ["string"],
      "dreamMoods": ["string"],
      "dreamRating": number
    }
  }
  ```

- **Errors**
  - `403 Forbidden`
    ```json
    {
      "error": "접근 권한이 없습니다."
    }
    ```

  - `404 Not Found`
    ```json
    {
      "error": "게시글을 찾을 수 없습니다."
    }
    ```
    또는
    ```json
    {
      "error": "삭제된 게시글입니다."
    }
    ```
    또는
    ```json
    {
      "error": "작성자 정보를 찾을 수 없습니다."
    }
    ```

  - `500 Internal Server Error`
    ```json
    {
      "error": "게시글을 불러오는 중 오류가 발생했습니다."
    }
    ```

##### 접근 제어
1. 공개 게시글
   - 모든 사용자 접근 가능

2. 비공개 게시글
   - 작성자만 접근 가능

3. 삭제된 게시글
   - 접근 불가

### 게시물 설정
#### 게시물 공개/비공개 설정
- **Endpoint**: `/api/post/private/[postId]`
- **Method**: `POST`

#### 스파크(좋아요) 처리
- **Endpoint**: `/api/post/spark/[postId]`
- **Method**: `POST`

## 기타 기능

### 추천
- **Endpoint**: `/api/recommends`
- **Method**: `GET`

### 신고
- **Endpoint**: `/api/report`
- **Method**: `POST`

### 토몽(꿈 해몽) 관련 API

#### 1. 토몽 스트리밍
- **Endpoint**: `/api/tomong`
- **Method**: `GET`
- **Description**: 앨런 AI에게 꿈 해몽을 요청하고 결과를 스트리밍으로 받습니다.

##### Request
- **Query Parameters**
  ```
  streamToken: string      // 스트리밍 인증 토큰
  postId: string          // 게시글 ID
  title: string           // 꿈 제목
  content: string         // 꿈 내용
  genre: string           // 꿈 장르
  mood: string           // 꿈 분위기
  rating: string         // 꿈 평점
  ```

##### Response
- **Success**  
  Server-Sent Events 스트림:
  ```
  data: {"type": "start", "data": {"content": "string"}}
  data: {"type": "streaming", "data": {"content": "string"}}
  data: {"type": "complete", "data": {"content": "string"}}
  ```

- **Errors**
  - `400 Bad Request`
    ```json
    {
      "error": "필수 정보가 누락되었습니다."
    }
    ```
  
  - `401 Unauthorized`
    ```json
    {
      "error": "Invalid or expired streaming token"
    }
    ```

#### 2. 토몽 읽기
- **Endpoint**: `/api/tomong/read/[postId]`
- **Method**: `GET`
- **Description**: 특정 게시글의 선택된 토몽 내용을 조회합니다.

##### Response
- **Success (200 OK)**
  ```json
  {
    "content": "string"
  }
  ```

- **Errors**
  - `400 Bad Request`
    ```json
    {
      "error": "선택된 토몽이 없거나 유효하지 않습니다."
    }
    ```
  
  - `404 Not Found`
    ```json
    {
      "error": "게시글을 찾을 수 없습니다."
    }
    ```

#### 3. 토몽 선택
- **Endpoint**: `/api/tomong/set/[postId]`
- **Method**: `POST`
- **Description**: 여러 토몽 중 하나를 선택합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN}
  ```

- **Body**
  ```json
  {
    "selectedIndex": number
  }
  ```

##### Response
- **Success (200 OK)**
  ```json
  {
    "message": "성공적으로 업데이트되었습니다.",
    "tomongSelected": number
  }
  ```

- **Errors**
  - `400 Bad Request`
    ```json
    {
      "error": "잘못된 요청입니다."
    }
    ```
  
  - `401 Unauthorized`
    ```json
    {
      "error": "인증이 필요합니다."
    }
    ```
  
  - `403 Forbidden`
    ```json
    {
      "error": "권한이 없습니다."
    }
    ```

#### 4. 스트리밍 토큰 발급
- **Endpoint**: `/api/tomong/streaming-token`
- **Method**: `POST`
- **Description**: 토몽 스트리밍을 위한 임시 토큰을 발급합니다.

##### Request
- **Headers**
  ```
  Authorization: Bearer {ID_TOKEN}
  ```

##### Response
- **Success (200 OK)**
  ```json
  {
    "streamToken": "string"
  }
  ```

- **Errors**
  - `401 Unauthorized`
    ```json
    {
      "error": "Unauthorized"
    }
    ```

##### 보안 고려사항
1. 스트리밍 토큰 관리
   - 임시 토큰 발급
   - 토큰 유효성 검증

2. 접근 제어
   - 토몽 선택은 작성자만 가능
   - 스트리밍은 인증된 사용자만 가능

3. 데이터 처리
   - SSE(Server-Sent Events) 스트리밍
   - 버퍼 관리
   - 상태 초기화