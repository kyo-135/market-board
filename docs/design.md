# market-board 설계

> 기획 원본. STEP 1에서 README에서 옮겨 왔습니다. 실행 방법·현재 상태는 [README](../README.md)를 보세요.

## 서비스 목적
Market Board는 개인 간 중고 물품 거래를 지원하는 웹 기반 게시판 서비스입니다.

사용자는 회원가입 및 로그인을 통해 상품을 등록하고 관리할 수 있으며, 다른 사용자가 등록한 상품을 조회하고 관심 상품을 저장할 수 있습니다.

본 프로젝트는 사용자 인증 및 인가, CRUD, URL 라우팅, 데이터베이스 관계 설계, HTTP 요청과 응답 등 전통적인 웹 서비스의 핵심 동작 원리를 이해하는 것을 개발 목표로 합니다.

## 기능
영역    구현할 기능    우선순위
회원    회원가입, 로그인, 로그아웃
인증·인가    로그인 확인, 작성자 권한 검증
상품    등록, 목록, 상세, 수정, 삭제
거래    판매중 / 예약중 / 판매완료
검색    상품명 키워드 검색
이미지    상품 이미지 업로드
찜    관심 상품 등록 및 취소
댓글    상품별 댓글 CRUD
채팅    판매자와 구매자 간 메시지

## 회원, 비회원 권한 구분
- 회원: 상품 등록, 상품 조회, 댓글 작성, 관심 상품 등록 가능
-  비회원: 상품 조회만 가능

## 필요한 페이지 / URL 목록

### 1. React 페이지 URL 및 API 엔드포인트

| 페이지 | React URL | HTTP Method | API 엔드포인트 | 주요 기능 |
|---|---|---|---|---|
| 메인 | `/` | GET | `/api/products` | 상품 목록 조회 및 검색 |
| 회원가입 | `/register/` | POST | `/api/auth/register` | 회원 생성 |
| 로그인 | `/login/` | POST | `/api/auth/login` | 사용자 인증 및 JWT 발급 |
| 로그아웃 | `/logout/` | POST (선택) | `/api/auth/logout` | Refresh Token 무효화 등 서버 측 로그아웃 처리 |
| 상품 등록 | `/products/new/` | POST | `/api/products` | 상품 생성 |
| 상품 상세 | `/products/:productId/` | GET | `/api/products/{productId}` | 상품 상세 조회 |
| 상품 수정 | `/products/:productId/edit/` | GET | `/api/products/{productId}` | 기존 상품 정보 불러오기 |
| 상품 수정 | `/products/:productId/edit/` | PATCH | `/api/products/{productId}` | 상품 정보 및 거래 상태 수정 |
| 상품 삭제 | `/products/:productId/delete/` | DELETE | `/api/products/{productId}` | 상품 삭제 처리 |
| 내 상품 | `/my/products/` | GET | `/api/users/me/products` | 내가 등록한 상품 목록 |
| 관심 상품 | `/wishes/` | GET | `/api/users/me/wishes` | 찜한 상품 목록 |
| 댓글 수정 | `/comments/:commentId/edit/` | GET | `/api/comments/{commentId}` | 기존 댓글 조회 |
| 댓글 수정 | `/comments/:commentId/edit/` | PATCH | `/api/comments/{commentId}` | 댓글 내용 수정 |
| 채팅 목록 | `/chats/` | GET | `/api/chats` | 참여 중인 채팅방 목록 |
| 채팅방 | `/chats/:chatId/` | GET | `/api/chats/{chatId}/messages` | 채팅 메시지 목록 조회 |
| 채팅방 | `/chats/:chatId/` | POST | `/api/chats/{chatId}/messages` | 채팅 메시지 전송 |

### 2. 별도 페이지가 필요하지 않은 API 엔드포인트

기존 React 페이지 안에서 버튼이나 입력 폼으로 처리할 수 있는 기능입니다.

| 기능 | React 사용 페이지 | HTTP Method | API 엔드포인트 |
|---|---|---|---|
| 관심 상품 등록 | 상품 상세 | POST | `/api/products/{productId}/wish` |
| 관심 상품 취소 | 상품 상세, 관심 상품 | DELETE | `/api/products/{productId}/wish` |
| 댓글 목록 조회 | 상품 상세 | GET | `/api/products/{productId}/comments` |
| 댓글 작성 | 상품 상세 | POST | `/api/products/{productId}/comments` |
| 댓글 삭제 | 상품 상세 | DELETE | `/api/comments/{commentId}` |
| 상품 이미지 등록 | 상품 등록·수정 | POST | `/api/products/{productId}/images` |
| 상품 이미지 삭제 | 상품 수정 | DELETE | `/api/images/{imageId}` |
| 채팅방 생성 | 상품 상세 | POST | `/api/products/{productId}/chats` |
| 채팅방 정보 조회 | 채팅방 | GET | `/api/chats/{chatId}` |

### 3. HTTP Method별 기능 구분

| HTTP Method | CRUD | 역할 | 예시 |
|---|---|---|---|
| GET | Read | 데이터 조회 | 상품 목록, 상품 상세 조회 |
| POST | Create | 새로운 데이터 생성 또는 동작 요청 | 회원가입, 상품 등록, 메시지 전송 |
| PUT | Update | 리소스 전체 교체 | 상품 정보 전체 교체 |
| PATCH | Update | 리소스 일부 수정 | 상품 가격 및 상태 변경 |
| DELETE | Delete | 데이터 삭제 | 상품 삭제, 관심 상품 취소 |

### 4. URL 파라미터 표기 방식

| 구분 | React Router | Spring Boot (`@PathVariable`) |
|---|---|---|
| 상품 ID | `:productId` | `{productId}` |
| 댓글 ID | `:commentId` | `{commentId}` |
| 채팅방 ID | `:chatId` | `{chatId}` |
| 실제 URL 예시 | `/products/1/` | `/api/products/1` |
| 역할 | 페이지 컴포넌트 선택 | API 함수 실행 및 데이터 처리 |

## 초기 데이터베이스 테이블과 필드

### ① User — 회원

회원가입, 로그인, 사용자 식별 및 상품 작성자 확인에 사용되는 테이블입니다.

| 필드 | 자료형 | 제약조건 | 설명 |
|---|---|---|---|
| `id` | BIGINT | PK | 사용자 고유 ID |
| `username` | VARCHAR(150) | UNIQUE, NOT NULL | 로그인 아이디 |
| `password` | VARCHAR(128) | NOT NULL | 해시 처리된 비밀번호 |
| `email` | VARCHAR(254) | 선택 | 이메일 |
| `first_name` | VARCHAR(150) | 선택 | 이름 |
| `last_name` | VARCHAR(150) | 선택 | 성 |
| `is_active` | BOOLEAN | DEFAULT TRUE | 계정 활성 여부 |
| `is_staff` | BOOLEAN | DEFAULT FALSE | 관리자 사이트 접근 권한 |
| `created_at` | DATETIME | NOT NULL | 가입일 |

### ② Product — 상품

상품 CRUD와 거래 상태 관리를 담당하는 핵심 테이블입니다.

| 필드 | 자료형 | 제약조건 | 설명 |
|---|---|---|---|
| `id` | BIGINT | PK | 상품 고유 ID |
| `seller_id` | BIGINT | FK, NOT NULL | 판매자 ID → User |
| `title` | VARCHAR(200) | NOT NULL | 상품명 |
| `description` | TEXT | NOT NULL | 상품 설명 |
| `price` | INTEGER | NOT NULL, CHECK ≥ 0 | 판매 가격 |
| `status` | VARCHAR(20) | NOT NULL | 거래 상태 |
| `created_at` | DATETIME | NOT NULL | 상품 등록일 |
| `updated_at` | DATETIME | NOT NULL | 마지막 수정일 |

**거래 상태**

| 저장값 | 화면 표시 |
|---|---|
| `selling` | 판매중 |
| `reserved` | 예약중 |
| `sold` | 판매완료 |

**설계 규칙**

- `seller_id`는 로그인한 사용자의 ID로 자동 지정합니다.
- 상품 수정 및 삭제 시 작성자 본인인지 서버에서 확인합니다.
- 상품 가격은 0 이상이어야 합니다.
- 거래 상태는 `selling`, `reserved`, `sold`로 제한합니다.

### ③ ProductImage — 상품 이미지

상품 하나에 여러 장의 이미지를 첨부할 수 있도록 분리한 테이블입니다.

| 필드 | 자료형 | 제약조건 | 설명 |
|---|---|---|---|
| `id` | BIGINT | PK | 이미지 고유 ID |
| `product_id` | BIGINT | FK, NOT NULL | 상품 ID → Product |
| `image` | VARCHAR(255) | NOT NULL | 이미지 파일 경로 |
| `sort_order` | INTEGER | DEFAULT 0 | 이미지 출력 순서 |
| `created_at` | DATETIME | NOT NULL | 업로드일 |

**설계 규칙**

- 하나의 상품에는 여러 개의 이미지를 등록할 수 있습니다.
- 실제 이미지 파일은 파일 저장소에 보관하고, 데이터베이스에는 경로를 저장합니다.
- `sort_order`를 통해 이미지 출력 순서를 관리합니다.

### ④ Wishlist — 관심 상품

회원이 관심 상품을 등록하거나 취소할 때 사용하는 테이블입니다.

| 필드 | 자료형 | 제약조건 | 설명 |
|---|---|---|---|
| `id` | BIGINT | PK | 관심 상품 고유 ID |
| `user_id` | BIGINT | FK, NOT NULL | 회원 ID → User |
| `product_id` | BIGINT | FK, NOT NULL | 상품 ID → Product |
| `created_at` | DATETIME | NOT NULL | 관심 상품 등록일 |

**설계 규칙**

- `UNIQUE(user_id, product_id)` 제약조건을 적용합니다.
- 동일 사용자가 동일 상품을 중복 등록할 수 없습니다.
- 사용자와 상품 사이의 N:M 관계를 연결하는 테이블입니다.

### ⑤ Comment — 상품 댓글

상품에 대한 질문이나 의견을 작성하는 기능입니다.

| 필드 | 자료형 | 제약조건 | 설명 |
|---|---|---|---|
| `id` | BIGINT | PK | 댓글 고유 ID |
| `product_id` | BIGINT | FK, NOT NULL | 상품 ID → Product |
| `author_id` | BIGINT | FK, NOT NULL | 작성자 ID → User |
| `content` | TEXT | NOT NULL | 댓글 내용 |
| `created_at` | DATETIME | NOT NULL | 작성일 |
| `updated_at` | DATETIME | NOT NULL | 수정일 |

**설계 규칙**

- 로그인한 회원만 댓글을 작성할 수 있습니다.
- 댓글 수정 및 삭제는 작성자 본인만 가능합니다.
- 초기 개발 범위에서는 대댓글과 댓글 좋아요 기능을 제외합니다.

### ⑥ ChatRoom — 채팅방

상품별로 구매자와 판매자가 대화할 수 있는 공간입니다.

| 필드 | 자료형 | 제약조건 | 설명 |
|---|---|---|---|
| `id` | BIGINT | PK | 채팅방 고유 ID |
| `product_id` | BIGINT | FK, NOT NULL | 거래 상품 ID → Product |
| `buyer_id` | BIGINT | FK, NOT NULL | 구매자 ID → User |
| `created_at` | DATETIME | NOT NULL | 채팅방 생성일 |

**설계 규칙**

- `UNIQUE(product_id, buyer_id)` 제약조건을 적용합니다.
- 동일 상품에 대해 같은 구매자가 채팅방을 중복 생성할 수 없습니다.
- 판매자 ID는 별도로 저장하지 않고 `Product.seller_id`를 참조합니다.
- 판매자는 자신의 상품에 구매자로 채팅방을 생성할 수 없습니다.

### ⑦ ChatMessage — 채팅 메시지

채팅방에 속한 실제 메시지를 저장하는 테이블입니다.

| 필드 | 자료형 | 제약조건 | 설명 |
|---|---|---|---|
| `id` | BIGINT | PK | 메시지 고유 ID |
| `room_id` | BIGINT | FK, NOT NULL | 채팅방 ID → ChatRoom |
| `sender_id` | BIGINT | FK, NOT NULL | 발신자 ID → User |
| `content` | TEXT | NOT NULL | 메시지 내용 |
| `created_at` | DATETIME | NOT NULL | 메시지 발송일 |
| `read_at` | DATETIME | NULL 허용 | 읽은 시각 |

**설계 규칙**

- 메시지 발신자는 해당 채팅방의 구매자 또는 판매자여야 합니다.
- 초기에는 일반적인 메시지 저장 및 조회 기능을 구현합니다.
- 이후 WebSocket 기반 실시간 채팅으로 확장할 수 있습니다.

## 테이블 관계와 삭제 규칙

| 관계 | 형태 | 삭제 시 동작 |
|---|---|---|
| User → Product | 1:N | 사용자 삭제 시 상품 삭제 |
| Product → ProductImage | 1:N | 상품 삭제 시 이미지 레코드 삭제 |
| User / Product → Wishlist | N:M | 사용자 또는 상품 삭제 시 관심 상품 기록 삭제 |
| Product → Comment | 1:N | 상품 삭제 시 댓글 삭제 |
| Product → ChatRoom | 1:N | 상품 삭제 시 채팅 기록 보존 |
| ChatRoom → ChatMessage | 1:N | 채팅방 삭제 시 메시지 삭제 |

**추가 고려사항**

상품 삭제 후에도 채팅 기록을 보존하려면 상품의 물리적 삭제 대신 Soft Delete 방식을 사용하거나, 채팅방이 삭제된 상품을 참조할 수 있도록 별도의 데이터 보존 정책을 설계해야 합니다.

## 기술 스택

| 구분 | 기술 | 주요 역할 |
|---|---|---|
| 아키텍처 | 프론트엔드·백엔드 분리 | 클라이언트와 서버 독립 운영 |
| 프론트엔드 | React | UI 구성, 페이지 라우팅, 사용자 상호작용 |
| 백엔드 | Kotlin + Spring Boot (Spring Data JPA, Flyway) | REST API, 인증·인가, 비즈니스 로직 |
| 데이터베이스 | PostgreSQL | 관계형 데이터 저장 및 관리 |
| 인증 | JWT | Access Token 기반 사용자 인증 |

## 추천 개발 순서
1단계. 프로젝트 초기 설정 및 개발 환경 구성

GitHub 저장소, React, Spring Boot, PostgreSQL 설정 및 프론트엔드·백엔드 연결 확인



2단계. 데이터베이스 설계 및 상품 조회 기능

User·Product 테이블 구현, 샘플 데이터 등록, 상품 목록·상세 조회 API와 화면 연결



3단계. 회원가입·로그인 및 인증·인가

비밀번호 해싱, JWT 발급, 현재 사용자 확인, 보호된 API 구현



4단계. 상품 CRUD 및 거래 상태 관리

상품 등록·수정·삭제, 작성자 권한 검증, 판매중·예약중·판매완료 상태 변경



5단계. 부가 기능 구현

상품 검색 → 이미지 업로드 → 찜 → 댓글 CRUD 순으로 기능 확장



6단계. 채팅 기능 구현

채팅방 생성, 메시지 저장·조회, 참여자 권한 검증. 실시간 채팅은 이후 확장



7단계. 테스트·예외 처리 및 마무리

권한 우회 테스트, 잘못된 요청 처리, 통합 동작 검증, README 작성