# 📦 엔티티와 컬럼명 추출

## 🗂️ 1. 회원 (member)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| MEM_ID | INT | PK, AUTO_INCREMENT | 회원 고유 식별번호 |
| MEM_EMAIL | VARCHAR(250) | UNIQUE | 회원 이메일 |
| MEM_PWD | VARCHAR(300) | NOT NULL | 회원 비밀번호 (암호화하여 저장) |
| MEM_NICK | VARCHAR(200) | NOT NULL | 닉네임 |
| MEM_PHONE | VARCHAR(11) | UNIQUE | 회원 전화번호 |
| MEM_ADDR | VARCHAR(255) | NOT NULL | 주소 |
| MEM_SOCIAL | VARCHAR(50) |  | 소셜 로그인 제공자 |
| MEM_STATUS | VARCHAR(50) | NOT NULL, DEFAULT 'ACTIVE' | 계정 상태 (ACTIVE, INACTIVE) |
| MEM_CREATED_AT | DATETIME | DEFAULT SYSDATE, NOT NULL | 가입 날짜 |
| MEM_UPDATED_AT | DATETIME | NOT NULL | 정보 수정 날짜 |
| MEM_INACTIVE_AT | DATETIME |  | 비활성화 날짜 |
| MEM_SOCIAL_ID | VARCHAR(100) |  | 소셜 UUID | 

> 보안상의 이유로 Token 저장을 권장하지 않는다고 합니다

## 🗂️ 2. 음식업체 (restaurants)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| REST_ID | INT | PK, AUTO_INCREMENT | 음식업체 식별번호 |
| REST_NAME | VARCHAR(100) | NOT NULL | 음식업체명 |
| REST_ADDR | VARCHAR(255) | NOT NULL | 음식업체 주소 |
| REST_PHONE | VARCHAR(20) | NOT NULL | 음식업체 전화번호 |
| REST_OPEN_TIME | VARCHAR(200) | |  운영시간 |
| REST_CLOSED_DAY | VARCHAR(100) | | 휴무일 |
| REST_INFO | VARCHAR(1000) | | 소개글 |
| REST_NOTE | VARCHAR(600) | | 공지글 | 
| REST_MINI_AMT_ODR | NOT NULL | 최소 주문 금액 |
| REST_STANDARD_AMT | NOT NULL | 기준 금액 |
| REST_DEL_FEE | NOT NULL | 배달비 |
| REST_COOK_TIME | NOT NULL | 조리 시간 |

## 🗂️ 2-1. 비즈니스 회원 (business member)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| BIS_MEM_ID | INT | PK, AUTO_INCREMENT | 비즈니스 회원 식별번호 |
| BIS_MEM_PWD | VARCHAR(300) | NOT NULL | 비즈니스 회원 비밀번호 |
| BIS_MEM_NAME | VARCHAR(200) | NOT NULL | 비즈니스 회원명 |
| BIS_MEM_ADDR | VARCHAR(255) | NOT NULL | 사업자 주소 |
| BIS_REGIST_NUM | INT | UNIQUE | 사업자 등록 번호

## 🗂️ 3. 메뉴 (menus)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| MNU_ID | INT | PK, AUTO_INCREMENT | 메뉴 식별번호 |
| REST_NO | INT | FK, NOT NULL | 음식점 식별자 |
| MNU_NAME | VARCHAR(100) | NOT NULL | 메뉴 이름 |
| MNU_DESC | VARCHAR(500) |  | 메뉴 설명 |
| MNU_PRICE | INT | NOT NULL | 메뉴 가격 |
| MNU_AVAILABLE | BOOLEAN | DEFAULT TRUE | 판매 가능 여부 |
| MNU_CREATED_AT | DATETIME |  | 등록 날짜 |
| MNU_UPDATED_AT | DATETIME |  | 수정 날짜 |

## 3-1. 메뉴 사진 (menu_img_tb)
| 컬럼명                  | 데이터 타입       | 제약 조건                      | 설명          |
| -------------------- | ------------ | -------------------------- | ----------- |
| MNU_IMG_ID         | INT          | PK, AUTO_INCREMENT        | 메뉴 이미지 식별번호   |
| MNU_NO              | INT          | FK, NOT NULL               | 메뉴 아이디       |
| MNU_IMG_ORG_NAME | VARCHAR(500) | NOT NULL | 이미지 원본 이름 |
| MNU_IMG_PATH_NAME  | VARCHAR(1000) | NOT NULL                   | 이미지 경로(URL) |
| MNU_IMG_UPLOAD_AT | DATETIME     | DEFAULT SYSDATE | 업로드 일자      |

## 3-2. 메뉴 사진
|  컬럼명  |  데이터 타입  |  제약 조건  |  설명  |
|   ---   |   -------   |    ----    |   ---  |
| MENU_IMG_SQ | INT | PK, AUTO_INCREMENT | 메뉴 사진 식별자 |
| MENU_NO | INT | FK, NOT NULL | 메뉴 식별자 |
| ORIGIN_NAME | VARCHAR(255) |  | 기존 파일 이름 |
| CHANGE_NAME | VARCHAR(255) |  | 변경 파일 이름 |

## 🗂️ 4. 주문 (orders)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| ORD_ID | INT | PK, AUTO_INCREMENT | 주문 식별번호 |
| MEM_NO | INT | FK, NOT NULL | 주문한 회원 아이디 |
| REST_NO | INT | FK, NOT NULL | 주문한 음식점 아이디 |
| ORD_ORDER_STATUS | VARCHAR(50) | NOT NULL | 주문 상태 |
| ORD_CREATED_AT | DATETIME |  | 주문 날짜 |

## 🗂️ 5. 주문 상세 (order_items)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| ORD_IT_ID | INT | PK, AUTO_INCREMENT | 주문 상세 식별번호 |
| ORD_NO | INT | FK, NOT NULL | 주문 식별자 |
| MNU_NO | INT | FK, NOT NULL | 메뉴 식별자 |
| ORD_IT_AMOUNT | INT | NOT NULL | 수량 |

## 🗂️ 6. 채팅방 (chat_rooms)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| CTR_ID | INT | PK, AUTO_INCREMENT | 채팅방 식별번호 |
| MEM_NO | INT | FK, NOT NULL | 주문자 식별자 |
| REST_NO | INT | FK, NOT NULL | 음식점 식별자 |
| CTR_IS_ACTIVE | BOOLEAN | DEFAULT TRUE | 채팅방 활성화 상태 |
| CTR_CREATED_AT | DATETIME |  | 채팅방 생성 날짜 |

## 🗂️ 7. 채팅 메시지 (chat_messages)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| CTM_ID | INT | PK, AUTO_INCREMENT | 메시지 식별번호 |
| CTR_NO | INT | FK, NOT NULL | 채팅방 식별자 |
| CTM_SENDER_ID | INT | NOT NULL | 발신자 식별자 |
| CTM_SENDER_TYPE | VARCHAR(20) | NOT NULL | 발신자 유형 (USER, ADMIN) |
| CTM_MESSAGE_CONT | VARCHAR(1000) | NOT NULL | 메시지 내용 |
| CTM_SENT_AT | DATETIME |  | 메시지 전송 날짜 |

## 🗂️ 8. 관리자 (administrators)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| ADM_ID | INT | PK, AUTO_INCREMENT | 관리자 식별번호 |
| ADM_EMAIL | VARCHAR(255) | NOT NULL, UNIQUE | 관리자 이메일 |
| ADM_PWD | VARCHAR(255) | NOT NULL | 관리자 비밀번호 (암호화) |
| ADM_NAME | VARCHAR(50) |  | 관리자 이름 |
| ADM_CREATED_AT | DATETIME |  | 등록 날짜 |

## 🗂️ 9. 블랙리스트 (blacklists)

| 컬럼명 | 데이터 타입 | 제약 조건 | 설명 |
|--------|--------------|-------------|------|
| BLK_ID | INT | PK, AUTO_INCREMENT | 블랙리스트 식별번호 |
| MEM_NO | INT | FK | 회원식별번호 |
| REST_NO | INT | FK | 업체식별번호 |
| BLK_REASON | VARCHAR(500) |  | 블랙리스트 등록 사유 |
| BLK_CREATED_AT | DATETIME |  | 등록 날짜 |
| BLK_ACTIVE | BOOLEAN | DEFAULT TRUE | 활성화 여부 (해제 시 FALSE) |
| ADM_NO | INT | FK, NOT NULL | 등록/해제 처리한 관리자 식별자 |

## 🗂️ 10. 리뷰 (review)
| 컬럼명  | 데이터 타입  | 제약 조건   | 설명 |
| ---------------- | ------------- | -------------------------- | --------- |
| REV_ID | INT           | PK, AUTO_INCREMENT        | 리뷰 식별번호     |
| ORD_NO          | INT           | FK, NOT NULL               | 주문 식별번호     |
| MEM_NO          | INT           | FK, NOT NULL               | 작성자 회원 아이디 |
| REST_NO         | INT           | FK, NOT NULL               | 음식점 아이디    |
| REV_SCORE       | INT           | NOT NULL                   | 평점 (1~5) |
| REV_CONTENT     | VARCHAR(1000) |                            | 리뷰 내용     |
| REV_CREATED_AT | DATETIME      | DEFAULT SYSDATE | 작성일       |

## 10-1. 리뷰 사진
| 컬럼명                  | 데이터 타입       | 제약 조건                      | 설명          |
| -------------------- | ------------ | -------------------------- | ----------- |
| REV_IMG_ID         | INT          | PK, AUTO_INCREMENT        | 리뷰 이미지 식별번호   |
| REV_NO              | INT          | FK, NOT NULL               | 리뷰 아이디       |
| REV_IMG_ORG_NAME | VARCHAR(500) | NOT NULL | 이미지 원본 이름 |
| REV_IMG_PATH_NAME  | VARCHAR(1000) | NOT NULL                   | 이미지 경로(URL) |
| REV_IMG_UPLOAD_AT | DATETIME     | DEFAULT SYSDATE | 업로드 일자      |

## 10-2. 리뷰 사진
|  컬럼명  |  데이터 타입  |  제약 조건  |  설명  |
|   ---   |   -------   |    ----    |   ---  |
| REVIEW_IMG_SQ | INT | PK, AUTO_INCREMENT | 리뷰 사진 식별자 |
| REVIEW_NO | INT | FK, NOT NULL | 리뷰 식별자 |
| ORIGIN_NAME | VARCHAR(255) |  | 기존 파일 이름 |
| CHANGE_NAME | VARCHAR(255) |  | 변경 파일 이름 |

## 🗂️ 11. 신고 (hardships)
| 컬럼명              | 데이터 타입       | 제약 조건                      | 설명                          |
| ---------------- | ------------ | -------------------------- | --------------------------- |
| REP_ID          | INT          | PK, AUTO_INCREMENT        | 신고 식별 번호                       |
| REP_TYPE        | VARCHAR(50)  | NOT NULL                   | 신고 유형 (리뷰/회원/업체/배달 등)          |
| REP_TARGET_ID  | INT          | NOT NULL                   | 대상 아이디 |
| REP_REASON      | VARCHAR(500) | NOT NULL                   | 신고 사유                       |
| REP_MEM_NO     | INT          | FK, NOT NULL               | 신고자 회원 아이디                   |
| REP_CREATED_AT | DATETIME     | DEFAULT SYSDATE | 신고 날짜 |

## 11-1. 신고 첨부파일
| 컬럼명                  | 데이터 타입       | 제약 조건                      | 설명           |
| -------------------- | ------------ | -------------------------- | ------------ |
| REP_ATT_ID         | INT          | PK, AUTO_INCREMENT        | 첨부파일 식별 번호    |
| REP_NO              | INT          | FK, NOT NULL               | 신고 아이디        |
| REP_IMG_ORG_NAME | VARCHAR(500) | NOT NULL | 이미지 원본 이름 |
| REP_ATT_PATH_NAME       | VARCHAR(1000) | NOT NULL                   | 첨부파일 경로(URL) |
| REP_ATT_UPLOAD_AT | DATETIME     | DEFAULT SYSDATE | 업로드 일자       |

## 11-2. 신고 첨부파일
|  컬럼명  |  데이터 타입  |  제약 조건  |  설명  |
|   ---   |   -------   |    ----    |   ---  |
| REPORT_IMG_SQ | INT | PK, AUTO_INCREMENT | 신고 사진 식별자 |
| REPORT_NO | INT | FK, NOT NULL | 신고 식별자 |
| ORIGIN_NAME | VARCHAR(255) |  | 기존 파일 이름 |
| CHANGE_NAME | VARCHAR(255) |  | 변경 파일 이름 |

## 🗂️ 12. 결제 (payment)
| 컬럼명                        | 데이터 타입       | 제약 조건               | 설명                           |
| -------------------------- | ------------ | ------------------- | ---------------------------- |
| PAY_ID               | INT          | PK, AUTO_INCREMENT | 결제 식별번호                       |
| ORD_NO                | INT          | FK, NOT NULL        | 주문 아이디 (order_id)            |
| PAY_ORD_TOTAL_PRICE | INT          | NOT NULL            | 총 결제 금액 (price)              |
| PAY_METHOD            | VARCHAR(50)  | NOT NULL            | 결제 수단 (card, kakao 등)        |
| PAY_PG                | VARCHAR(50)  |                     | PG사 이름 (kcp, toss 등)         |
| PAY_APPROVE_NO       | VARCHAR(100) |                     | PG사 승인번호                     |
| PAY_STATUS            | VARCHAR(50)  | NOT NULL            | 결제 상태 (PAID, CANCELED 등)     |
| PAY_DATE              | DATETIME     |                     | 결제 승인 시각 (purchased_at)     |
| PAY_CANCEL_AT        | DATETIME     |                     | 결제 취소 시각 (cancelled_at)     |
| PAY_RECEIPT_ID       | VARCHAR(100) |                     | Bootpay 영수증 아이디 (receipt_id) |
| PAY_RECEIPT_URL      | VARCHAR(500) |                     | Bootpay 영수증 URL              |
