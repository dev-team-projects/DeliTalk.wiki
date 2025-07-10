# 📦 엔티티와 컬럼명 추출

## 🗂️ 1. 회원 (users)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| MEM_SQ | INT | PK, AUTO_INCREMENT | 회원 고유 식별자 |
| MEM_EMAIL | VARCHAR(250) | NOT NULL, UNIQUE | 회원 이메일 |
| MEM_PWD | VARCHAR(300) | NOT NULL | 회원 비밀번호 (암호화하여 저장) |
| MEM_NICK | VARCHAR(200) | NOT NULL | 닉네임 |
| MEM_PHONE | VARCHAR(18) | NOT NULL | 회원 전화번호 |
| MEM_ADDR | VARCHAR(255) |  | 주소 |
| MEM_SOCIAL | VARCHAR(50) |  | 소셜 로그인 제공자 |
| MEM_STATUS | VARCHAR(50) | NOT NULL, DEFAULT 'ACTIVE' | 계정 상태 (ACTIVE, INACTIVE) |
| MEM_CREATED_AT | DATETIME |  | 가입 날짜 |
| MEM_UPDATED_AT | DATETIME |  | 정보 수정 날짜 |
| MEM_INACTIVE_AT | DATETIME |  | 비활성화 날짜 |

## 🗂️ 2. 음식점 (restaurants)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| REST_SQ | INT | PK, AUTO_INCREMENT | 음식점 식별자 |
| REST_NAME | VARCHAR(100) | NOT NULL | 음식점 이름 |
| REST_ADDR | VARCHAR(255) | NOT NULL | 주소 |
| REST_PHONE | VARCHAR(20) |  | 전화번호 |
| REST_ACTIVE | BOOLEAN | DEFAULT TRUE | 활성화 상태 |
| REST_REPORT_COUNT | INT | DEFAULT 0 | 신고 횟수 |
| REST_CREATED_AT | DATETIME |  | 등록 날짜 |
| REST_UPDATED_AT | DATETIME |  | 정보 수정 날짜 |

## 🗂️ 3. 메뉴 (menus)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| MNU_SQ | INT | PK, AUTO_INCREMENT | 메뉴 식별자 |
| REST_NO | INT | FK, NOT NULL | 음식점 식별자 |
| MNU_NAME | VARCHAR(100) | NOT NULL | 메뉴 이름 |
| MNU_DESC | VARCHAR(500) |  | 메뉴 설명 |
| MNU_PRICE | INT | NOT NULL | 메뉴 가격 |
| MNU_AVAILABLE | BOOLEAN | DEFAULT TRUE | 판매 가능 여부 |
| MNU_CREATED_AT | DATETIME |  | 등록 날짜 |
| MNU_UPDATED_AT | DATETIME |  | 수정 날짜 |

## 🗂️ 4. 주문 (orders)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| ORD_SQ | INT | PK, AUTO_INCREMENT | 주문 식별자 |
| MEM_NO | INT | FK, NOT NULL | 주문한 회원 식별자 |
| REST_NO | INT | FK, NOT NULL | 주문한 음식점 식별자 |
| ORD_TOTAL_PRICE | INT | NOT NULL | 총 결제 금액 |
| ORD_PAYMENT_STATUS | VARCHAR(50) | NOT NULL | 결제 상태 |
| ORD_ORDER_STATUS | VARCHAR(50) | NOT NULL | 주문 상태 |
| ORD_CREATED_AT | DATETIME |  | 주문 날짜 |

## 🗂️ 5. 주문 상세 (order_items)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| ORD_IT_SQ | INT | PK, AUTO_INCREMENT | 주문 상세 식별자 |
| ORD_NO | INT | FK, NOT NULL | 주문 식별자 |
| MNU_NO | INT | FK, NOT NULL | 메뉴 식별자 |
| ORD_IT_AMOUNT | INT | NOT NULL | 수량 |

## 🗂️ 6. 채팅방 (chat_rooms)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| CTR_SQ | INT | PK, AUTO_INCREMENT | 채팅방 식별자 |
| MEM_NO | INT | FK, NOT NULL | 주문자 식별자 |
| REST_NO | INT | FK, NOT NULL | 음식점 식별자 |
| CTR_IS_ACTIVE | BOOLEAN | DEFAULT TRUE | 채팅방 활성화 상태 |
| CTR_CREATED_AT | DATETIME |  | 채팅방 생성 날짜 |

## 🗂️ 7. 채팅 메시지 (chat_messages)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| CTM_SQ | INT | PK, AUTO_INCREMENT | 메시지 식별자 |
| CTR_NO | INT | FK, NOT NULL | 채팅방 식별자 |
| CTM_SENDER_ID | INT | NOT NULL | 발신자 식별자 |
| CTM_SENDER_TYPE | VARCHAR(20) | NOT NULL | 발신자 유형 (USER, ADMIN) |
| CTM_MESSAGE_CONT | VARCHAR(1000) | NOT NULL | 메시지 내용 |
| CTM_SENT_AT | DATETIME |  | 메시지 전송 날짜 |

## 🗂️ 8. 관리자 (administrators)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| ADM_SQ | INT | PK, AUTO_INCREMENT | 관리자 식별자 |
| ADM_EMAIL | VARCHAR(255) | NOT NULL, UNIQUE | 관리자 이메일 |
| ADM_PWD | VARCHAR(255) | NOT NULL | 관리자 비밀번호 (암호화) |
| ADM_NAME | VARCHAR(50) |  | 관리자 이름 |
| ADM_CREATED_AT | DATETIME |  | 등록 날짜 |

## 🗂️ 9. 블랙리스트 (blacklists)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| BLK_SQ | INT | PK, AUTO_INCREMENT | 블랙리스트 식별자 |
| MEM_NO | INT | FK | 블랙리스트에 등록된 회원 식별자 |
| REST_NO | INT | FK | 블랙리스트에 등록된 음식점 식별자 |
| BLK_REASON | VARCHAR(500) |  | 블랙리스트 등록 사유 |
| BLK_CREATED_AT | DATETIME |  | 등록 날짜 |
| BLK_ACTIVE | BOOLEAN | DEFAULT TRUE | 활성화 여부 (해제 시 FALSE) |
| ADM_NO | INT | FK, NOT NULL | 등록/해제 처리한 관리자 식별자 |

