# 4_state_redux_toolkit

Redux Toolkit（RTK）を使った最小構成のカウンターアプリ。  
`Provider` で Redux ストアをアプリ全体へ渡し、`useSelector` と `useDispatch` を使って状態を操作するシンプルな構成です。

---

## 使用技術

- React 18
- Redux Toolkit
- react-redux
- TypeScript
- CRA (Create React App)

---

## 🧱 ディレクトリ構成

```
src/
├── App.tsx
├── Counter.tsx
├── counterSlice.ts
├── store.ts
└── index.tsx
```

---

## 🚀 アプリの概要

### 1. **App.tsx（ストアの提供）**

`Provider` を使って Redux ストアをアプリ全体に共有しています。

```tsx
import { Provider } from 'react-redux';
import store from './store';
import Counter from './Counter';

const App: React.FC = () => (
  <Provider store={store}>
    <Counter />
  </Provider>
);

export default App;
```

---

### 2. **Counter.tsx（状態の取得・操作）**

- `useSelector` で `state.counter.value` を取得
- `useDispatch` で increment / decrement / incrementByAmount(5) を dispatch

```tsx
const count = useSelector((state: RootState) => state.counter.value);
const dispatch = useDispatch<AppDispatch>();
```

UI は以下の 3 ボタン：

- Increment（+1）
- Decrement（-1）
- Increment by 5（+5）

---

### 3. **counterSlice.ts（状態と Reducer）**

Redux Toolkit の `createSlice` を使用し、State と Reducer を定義。  
`increment`、`decrement`、`incrementByAmount` などが自動生成されます。

---

### 4. **store.ts（ストア作成）**

`configureStore` を使ってスライスをまとめて Redux ストアを構築しています。

---

## 🧪 起動方法

```bash
npm install
npm start
```

http://localhost:3000 にアクセス。

---

## 🎯 このサンプルで学べること

- Redux Toolkit の `createSlice` の基本
- `useSelector` による状態取得
- `useDispatch` によるアクション実行
- Provider でストアを渡す構成
- TypeScript による Redux の型定義（RootState / AppDispatch）
