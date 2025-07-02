> 작성자 : 임성준, 정혜영, 이윤서

---

# TanStack Query

- **`서버 상태를 자동으로 캐싱`** 합니다.
- **`로딩/에러 상태를 쉽게 관리`** 합니다.
  - ➡️ **`데이터 패칭 로직의 생산성과 일관성 향상`**
- useEffect 기반 코드의 복잡성을 줄일 수 있습니다.

> 주로 서버에서 가져온 데이터를 관리하는데 중점을 둡니다.

---

## 데이터 패칭 예제

```plaintext
GET /api/users
```

---

### 1. 기존 방식: `useEffect + useState`

```jsx
import { useEffect, useState } from 'react';
import axios from 'axios';

function UserList() {
  const [users, setUsers] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [isError, setIsError] = useState(false);

  useEffect(() => {
    setIsLoading(true);
    setIsError(false);

    axios
      .get('/api/users')
      .then((res) => {
        setUsers(res.data);
      })
      .catch((err) => {
        console.error(err);
        setIsError(true);
      })
      .finally(() => {
        setIsLoading(false);
      });
  }, []);

  if (isLoading) return <p>Loading...</p>;
  if (isError) return <p>Error fetching users</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

#### 단점

- 상태 변수(`isLoading`, `isError`, `users`)가 많아집니다.
- 에러 처리, 로딩 처리 반복합니다.
- 캐싱 없음 ➡️ 매번 새로 요청합니다.
- 재요청, refetch, stale control 기능 없습니다.

---

### 2. TanStack Query 방식

```jsx
import { useQuery } from '@tanstack/react-query';
import axios from 'axios';

const fetchUsers = async () => {
  const { data } = await axios.get('/api/users');
  return data;
};

function UserList() {
  const {
    data: users,
    isLoading,
    isError,
  } = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
    staleTime: 1000 * 60 * 5, // 5분간 캐싱
  });

  if (isLoading) return <p>Loading...</p>;
  if (isError) return <p>Error fetching users</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

#### 장점

- 로딩/에러 상태 자동 제공
  - 데이터 fetching 상태(loading, error, success)를 자동으로 관리해 UI 처리가 간편합니다.
- `queryKey`로 캐시 구분 및 자동 관리
  - 동일한 쿼리를 구분하고, 효율적으로 캐싱/갱신 관리가 가능합니다.
- 배경 refetch
  - 사용자가 화면에 머무는 동안에도 데이터 최신 상태 유지합니다.
- 캐싱
  - 가져온 데이터를 자동으로 캐싱하고 관리합니다.
- retry
  - 실패 시 자동 재시도를 통해 네트워크 불안정 상황에도 안정성을 확보합니다.
- 로딩 스피너
  - 로딩 상태 값으로 스피너 등 UI 요소 손쉽게 처리합니다.
- prefetch
  - 페이지 이동 전에 데이터를 미리 가져와 빠르게 전환합니다.
- 코드가 간결하고 재사용성 높음
  - 선언적 API 덕분에 코드 유지보수성과 재사용성을 향상 시킵니다.

