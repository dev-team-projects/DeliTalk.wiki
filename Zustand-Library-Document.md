> 작성자 : 임성준, 정혜영, 이윤서

---

# Zustand

_~~Zustand를 들어가기 전에..~~_

## Redux 방식

### actions.js

```js
export const INIT_CHARACTER = 'INIT_CHARACTER';
export const MAIN_CHARACTER = 'MAIN_CHARACTER';
export const MAIN_CHARACTER_DEPT = 'MAIN_CHARACTER_DEPT';

// Action Creator 함수
export const initChar = () => ({
  type: INIT_CHARACTER,
});
export const mainChar = (newPosition) => ({
  type: MAIN_CHARACTER,
  payload: newPosition,
});
export const mainCharDept = (newPosition) => ({
  type: MAIN_CHARACTER_DEPT,
  payload: newPosition,
});
```

- type은 지정된 필수 속성이지만 payload는 지정된 속성이 아닙니다.(관행)

### reducer.js

```js
import {
  INIT_CHARACTER,
  MAIN_CHARACTER,
  MAIN_CHARACTER_DEPT,
} from '../actions/actions';

const initialState = {
  name: '',
  currentPosition: [280, 0, -355],
  deptInitPosition: [0, 0, 0],
};

export function mainCharReducer(state = initialState, action) {
  switch (action.type) {
    case INIT_CHARACTER:
      return {
        ...state,
        name: '',
        currentPosition: [280, 0, -355],
        deptInitPosition: [0, 0, 0],
      };
    case MAIN_CHARACTER:
      // console.log('action.payload', action.payload)
      return {
        ...state,
        name: 'SJ',
        currentPosition: action.payload,
        deptInitPosition: state.deptInitPosition,
      };
    case MAIN_CHARACTER_DEPT:
      return {
        ...state,
        name: 'SJ',
        currentPosition: state.currentPosition,
        deptInitPosition: action.payload,
      };
    default:
      return state;
  }
}
```

### store.js

```js
import { createStore } from 'redux';
import rootReducer from '../reducers/rootReducer';

// 스토어 정의
const store = createStore(rootReducer);

export default store;
```

### rootReducer.js

```js
import { combineReducers } from 'redux';
import { mainCharReducer } from './mainCharReducer';
// ...

// 모든 리듀서 결합 - 성준
const rootReducer = combineReducers({
  mChar: mainCharReducer,
  // ...
});

export default rootReducer;
```

### App.jsx

```jsx
<Provider store={store}>
  <BrowserRouter>{/* ... */}</BrowserRouter>
</Provider>
```

### 상태 구독

```jsx
const myChar = useSelector((state) => state.mChar);
//...

useEffect(() => {
  dispatch(mainChar(targetPosition));
}, [targetPosition]);
```

## Recoil 방식

### atom.js

```js
import { atom } from 'recoil';

export const isStartScene = atom({
  key: 'isStart',
  default: false,
});
```

### jsx

```jsx
// ...
const setStart = useSetRecoilState(isStartScene);
//...

return (
  <motion.group
    onAnimationComplete={() => setStart(true)}
    {/* ... */}
  >
    <Text3D
      {...fontStyle}
    >
      Hello Seong Jun
      <meshNormalMaterial />
    </Text3D>
    {/* ... */}
  </motion.group>;
)
```

```jsx
// ...
const isStart = useRecoilValue(isStartScene)

return (
  {isStart && <Car />}
  // ...
)
```

## Zustand

### store.js

```js
// ...

// 초기 상태
const initialState = {
  keyword: '',
  checkIn: formatDate(checkInDate),
  checkOut: formatDate(checkOutDate),
  tripDay: 1,
  numberOfPeople: 2,
};

export const useAccomSearchStore = create(
  persist(
    (set, get) => ({
      initialState,
      setKeywordState: (value) => set({ keyword: value }),
      setCheckInState: (date) => set({ checkIn: date }),
      setCheckOutState: (date) => set({ checkOut: date }),
      setTripDayState: (day) => set({ tripDay: day }),
      setNumberOfPeople: (count) =>
        set({ numberOfPeople: count === 1 ? 2 : count }),
      resetState: () => set(initialState),
    }),
    {
      name: 'accomSearchStore',
      getStorage: () => localStorage,
      partialize: (state) => ({
        keyword: state.keyword,
        checkIn: state.checkIn,
        checkOut: state.checkOut,
        tripDay: state.tripDay,
        numberOfPeople: state.numberOfPeople,
      }),
    }
  )
);
```

### jsx

```jsx
const state = useAccomSearchStore((state) => state);

// or

const { checkIn, checkOut, tripDay } = useAccomSearchStore((state) => state);
const { setCheckInState, setCheckOutState, setTripDayState, resetState } =
  useAccomSearchStore((state) => state);
```

---

---

# Redux, Recoil 등 여러 상태관리 라이브러리가 있는데 `왜 Zustand인가`

> 여러 상태관리 라이브러리를 비교해봤을 때 Zustand가 훨씬 단순합니다.

### Redux

- 강력하지만 보일러플레이트가 많습니다.
- 설정이 복잡해 초반 진입 장벽이 높습니다.

### Recoil

- Recoil은 React 전용이고 아톰 기반의 관리 방식이 직관적입니다.
  - `useRecoilState`, `useRecoilValue` 같은 훅을 통해 atom을 직접 가져오고 업데이트합니다.
  - props drilling이 필요 없고, API 사용 방식이 React의 useState와 거의 유사합니다.
    ```jsx
    const [text, setText] = useRecoilState(textState);
    ```
- 공식적으로 Recoil은 SSR을 지원하지 않습니다.
  - Recoil은 기본적으로 CSR입니다.
- 커뮤니티 규모가 아직 작다고 판단했습니다.

~~_하지만 React + Spring Boot 조합일 경우 CSR 방식이므로 Recoil을 사용해도 무방합니다._~~

### Zustand

- Redux의 핵심 기능을 훨씬 단순하게 구현합니다.
  - 코드량이 적고 설정이 간편합니다.
- 리렌더링 최적화, 비동기 지원, 로컬스토리지 연동, 미들웨어 확장 등 실무에서 필요한 기능들을 쉽게 사용할 수 있습니다.

- useStore 훅을 통해 필요한 상태만 구독하는 구조가 성능 면에서도 효율적입니다.

> 확장성과 생산성을 모두 고려할 경우 Zustand가 더 낫습니다.

## 사용 예시

- 테마 설정
- 사용자 로그인 정보
- 모달 상태
- ~~_등등.._~~

## Zustand가 어떻게 단순하고 성능면에서 효율적인지

- Zustand의 가장 큰 매력은 단순한 API와 불필요한 리렌더링을 줄이는 성능 최적화에 있습니다.

  - 단순한 API
    > 전역 상태를 매우 간단하게 선언하고 관리할 수 있습니다. 별도의 Provider나 복잡한 boilerplate 코드가 필요 없습니다.
  - 불필요한 리렌더링 최소화
    > 선택적 구독(Selector)을 통해 필요한 상태만 구독할 수 있고, 상태가 변경될 때 관련된 컴포넌트만 리렌더링 됩니다.

- Redux는 상태를 만들기 위해 action, reducer, dispatch를 정의하고 연결해야 하는 보일러플레이트 코드가 많지만, Zustand는 단지 하나의 create 함수로 상태와 로직을 모두 정의할 수 있어서 코드가 훨씬 간결합니다.

- 그리고 성능 면에서는, Redux나 Context API는 상태가 바뀌면 해당 상태를 참조하는 모든 컴포넌트가 리렌더링되는 반면, Zustand는 useStore(selector)를 사용하면 필요한 상태만 구독하고 그 외 컴포넌트는 리렌더링되지 않아 불필요한 렌더링을 줄일 수 있습니다.
