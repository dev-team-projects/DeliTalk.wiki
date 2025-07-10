# 🛵 배달 웹사이트 DB 컨벤션 규칙

이 문서는 배달 웹사이트 프로젝트의 데이터베이스 설계 시 적용될 **명명 규칙 및 기타 컨벤션**을 정의합니다. 일관성 있는 규칙 적용을 통해 협업 효율성을 높이고, 유지보수를 쉽게 하기 위한 약속이라고 합니다.

---

## 📛 명명 규칙 (Naming Conventions)

### 1. 테이블명 (Table Names)
- **규칙**: 복수형 사용, 단어 구분은 `_` (언더바)
- **예시**:
  - `users`
  - `restaurants`
  - `order_items`
> 원래는 복수형_TB 를 할 생각이었는데 요새는 많이 사용하지 않는다고 해서 변경했습니다
---

### 2. 컬럼명 (Column Names)
- **규칙**: `snake_case` 사용  
- **기본 키 (PK)**: `[테이블 약자]_SQ`  
- **외래 키 (FK)**: `[참조 테이블 약자]_NO`  
- **일반 컬럼**: `[테이블 약자]_[컬럼명]`

#### 📌 테이블 약자 정의

| 테이블명       | 약자  |
|----------------|--------|
| Users          | MEM   |
| Restaurants    | REST    |
| Menus          | MNU    |
| Orders         | ORD    |
| OrderItems     | ORD_IT    |
| ChatRooms      | CTR    |
| ChatMessages   | CTM    |
| Administrators | ADM    |
| Blacklists     | BLK    |

#### 📝 예시
- `users` 테이블:  
  - `MEM_EMAIL`, `MEM_PWD`, `MEM_NICK`
- `restaurants` 테이블:  
  - `REST_NAME`, `REST_ADDR`
- `orders` 테이블:  
  - `ORD_TOTAL_PRICE`, `ORD_PAYMENT_STATUS`
> 컬럼명 테이블명 약자 _ 의미도 길면 약자로
---

### 3. 제약조건명 (Constraint Names)
- **규칙**: `[제약조건 약자]_[테이블명]` 형식  
- **형식 및 예시**:

| 제약조건 종류     | 형식                              | 예시                                     |
|------------------|-----------------------------------|------------------------------------------|
| 기본 키 (PK)     | `PK_[컬럼명]`                  | `PK_MEM_SQ`                               |
| 외래 키 (FK)     | `FK_[자식테이블명]_[참조컬럼명]` | `FK_orders_MEM_NO`                      |
| 고유 제약조건    | `UN_[테이블명]_[컬럼명]`         | `UN_users_MEM_EMAIL`                    |
| 체크 제약조건    | `CHK_[테이블명]_[컬럼명]`
| `CHK_blacklists_MEM_NO_or_REST_NO` |

---

## 📐 데이터 타입

| 항목        | 규칙 설명 |
|-------------|-----------|
| **문자열**   | `VARCHAR` — 적절한 길이 지정 |
| **숫자**     | `INT` 데이터에 맞는 타입 사용 |
| **날짜/시간**| `DATETIME` 사용 |
| **NULL 허용**| 기본적으로 `NOT NULL`, 허용 시 **명확한 사유** 주석으로 명시 |

---

> 제안이지 확정 사항 아닙니다.
