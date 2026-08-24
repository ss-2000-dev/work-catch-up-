# React Router の `useNavigate`・`useLocation` と Context(`AppContext`)の基礎知識

対象読者: 業務のReactコードを読んでいて `useNavigate`、`navigate(path, { state })`、`useLocation`、`AppContext` のようなコードに出会い、「何をしているのか分からない」となった初心者Webエンジニア向け。

**この文書は`front-end/`のサンプルには出てこない書き方の解説です。** このリポジトリの`front-end/`はGA4計測の都合で意図的にSPAルーター(react-router)を使わないMPA構成にしており([front-end.md](front-end.md) 2-8、[CLAUDE.md](CLAUDE.md)参照)、Contextも使っていません。ですが、世の中の一般的なSPAのReactプロジェクト(=あなたが業務で読んでいるコード)では、ここで説明する書き方が非常によく出てきます。「読んで理解できる」ことがこの文書のゴールで、`front-end/`のサンプルにこれらを導入することは想定していません。

前提知識として、`useState`・propsについては[front-end.md](front-end.md) 2-3・2-6を、React RouterとContextの一番基本的な形については[front-end.md](front-end.md) 2-7・2-8を先に読んでおくと理解が早いです。

---

## 1. まず全体像: この4つは何をするものか

| 名前 | 何をするものか | 一言でいうと |
|---|---|---|
| `<Link>` | 画面遷移用のリンクを**表示する** | クリックして遷移する「見た目」を作る |
| `useNavigate` | 画面遷移を**コードから実行する** | JavaScriptで「今すぐ遷移して」と命令する |
| `useLocation` | 今表示している**URLの情報を読む** | 「今どこにいるか」を取得する |
| `Context` / `AppContext` | コンポーネントをまたいで**値を共有する** | propsを介さずにデータを配る |

`useNavigate`と`useLocation`は前提として「React Router(react-router-dom)を使っている」ことが必要です。[front-end.md 2-8](front-end.md)で説明した`<BrowserRouter>`や`<Routes>`と同じ仕組みの上に乗っている機能です。

---

## 2. `useNavigate`: コードで画面遷移する

### 2-1. `<Link>`との違い

`<Link>`は「ユーザーがクリックするボタン・リンク」を表示するためのものです。一方、`useNavigate`は**JavaScriptの処理の中から遷移を実行したい**ときに使います。典型的には次のようなケースです。

- フォーム送信が成功したら、一覧画面に遷移する
- ログインしていないユーザーを、ログイン画面に強制的に飛ばす
- 「キャンセル」ボタンを押したら1つ前の画面に戻る
- 何かの処理が終わった後、条件によって遷移先を変える

```jsx
import { useNavigate } from "react-router-dom";

function UserCreateForm() {
  const navigate = useNavigate(); // 関数を取得する
  const [name, setName] = useState("");

  async function handleSubmit(e) {
    e.preventDefault();
    const res = await fetch("/api/users", {
      method: "POST",
      body: JSON.stringify({ name }),
    });
    const created = await res.json();

    // 保存に成功したら、詳細画面へコードから遷移する
    navigate(`/users/${created.id}`);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button type="submit">作成</button>
    </form>
  );
}
```

`<Link to="/users/1">`は「そこに置いておくとユーザーが押せるボタン」ですが、`navigate("/users/1")`は「今この瞬間、プログラム側の判断で遷移を実行する」という違いです。**`<Link>`で書けるものはできるだけ`<Link>`で書き、「処理の結果として遷移が必要」なときだけ`navigate`を使う**、というのが基本的な使い分けです。

### 2-2. よく使うパターン

```jsx
navigate("/users");          // 指定したパスに遷移する
navigate(-1);                 // ブラウザの「戻る」と同じ(1つ前の画面に戻る)
navigate("/login", { replace: true }); // 履歴を「置き換える」(戻るボタンで戻れないようにする)
```

`{ replace: true }`は、ログイン後のリダイレクトなど「今の画面には二度と戻ってほしくない」場面でよく使われます。指定しない場合は、通常の遷移と同様に履歴(ブラウザの「戻る」で辿れる記録)に追加されます。

### 2-3. `navigate`の第2引数の`state`: 見えないデータを次の画面に渡す

ここが業務コードで一番「?」となりやすいポイントです。

```jsx
navigate(`/users/${user.id}`, {
  state: { fromPage: "list", searchKeyword: keyword },
});
```

第2引数のオブジェクトに`state`を渡すと、**URLには一切現れない形で**、遷移先の画面にデータを持ち込めます。「URLパラメータ(`/users/:id`)」や「クエリ文字列(`?keyword=foo`)」と違い、URLバーを見ても中身は分かりません。

**何のために使うか**: 一覧画面から詳細画面に遷移するときに、「どの検索条件で表示していた一覧から来たか」を持ち回りたい、といったケースです。URLに含めるほどではない、その場限りの受け渡し用データを渡すのに向いています。

**重要な注意点(ここを知らないと必ずハマります)**:
- `state`は**ブラウザの履歴(history)に紐づくメモリ上のデータ**です。ページをリロードすると消えます
- 直接そのURLをブックマークしたり、他人に共有したりしても`state`は復元されません
- つまり「リロードされても消えては困るデータ」(認証情報や、そのページの表示に必須なデータ)を`state`に入れるのは設計ミスです。そういうデータはURLのパラメータにするか、サーバーから取得し直す設計にすべきです

---

## 3. `useLocation`: 今の画面の情報を読み取る

`useLocation`は、現在のURLに関する情報が入ったオブジェクトを返すフックです。

```jsx
import { useLocation } from "react-router-dom";

function SomeComponent() {
  const location = useLocation();
  console.log(location);
  // {
  //   pathname: "/users/123",
  //   search: "?tab=profile",
  //   hash: "",
  //   state: { fromPage: "list" }, // navigateのstateで渡された値
  //   key: "ac3df4"
  // }
}
```

| プロパティ | 内容 | よくある使いみち |
|---|---|---|
| `pathname` | `/users/123` のようなパス部分 | 現在のパスによってナビゲーションのハイライトを切り替える |
| `search` | `?tab=profile` のようなクエリ文字列(生の文字列) | `new URLSearchParams(location.search)` でパースして使う |
| `state` | `navigate(path, { state })`で渡された値 | 前の画面から渡された一時データを読む |
| `key` | この履歴エントリを識別するID | 通常あまり直接使わない |

### 3-1. `useNavigate`とセットで使う例(2-3の続き)

```jsx
// UserListPage.tsx (遷移元)
navigate(`/users/${user.id}`, { state: { fromPage: "list" } });
```

```jsx
// UserDetailPage.tsx (遷移先)
function UserDetailPage() {
  const location = useLocation();
  const fromPage = location.state?.fromPage; // "list" が入っている

  return (
    <div>
      {fromPage === "list" && <a href="/users">← 一覧に戻る</a>}
      {/* ... */}
    </div>
  );
}
```

`location.state`は`navigate`で渡さなかった場合は`undefined`になります。**直接URLを打って来た場合やリロードした場合は必ず`undefined`になる**ため、`location.state?.fromPage`のように必ずオプショナルチェイニング(`?.`)や存在チェックをして使う必要があります。ここを怠ると、リロードした瞬間にエラーになるコードになりがちです。

### 3-2. `useParams`・クエリ文字列との違い(整理)

業務コードでは「今の画面の状態」を取得する方法が3つ混在しているように見えて混乱しやすいので整理します。

```jsx
// URL: /users/123?tab=profile  (navigateで { state: {...} } 付きで遷移してきた場合)

useParams();     // { userId: "123" }               ← URLの:idのようなパス変数
useLocation().search; // "?tab=profile"              ← URLのクエリ文字列(生文字列)
useLocation().state;  // navigateで渡したオブジェクト  ← URLに現れない一時データ
```

- **URLに残ってほしい情報**(共有・ブックマーク・リロードされても保持したい)→ パスパラメータかクエリ文字列
- **その場限りの受け渡しでよい情報**(リロードで消えてもよい)→ `navigate`の`state`

---

## 4. Context と `AppContext`: propsを介さずにデータを共有する

### 4-1. まず基本のおさらい

Context自体の基本形は[front-end.md 2-7](front-end.md)で説明した通りです。`createContext`でContextを作り、`<Xxx.Provider value={...}>`で値を配り、`useContext(Xxx)`で下位のどのコンポーネントからでも取得する、という3ステップでした。

### 4-2. `AppContext`という名前について

**`AppContext`はReactの組み込み機能の名前ではありません。** 「アプリ全体で共有したい値をまとめて置く1つのContext」に、開発者がそう名付けているだけの、よくある命名の慣習です。同じ意味で`GlobalContext`、`AppProvider`と呼ばれることもあります。初めて見て「Reactの標準機能かな?」と思っても検索しても出てこないのはこのためです。

実務でよく見る形はこのようになっています。

```tsx
// contexts/AppContext.tsx
import { createContext, useContext, useState, type ReactNode } from "react";

type User = { id: string; name: string } | null;

type AppContextValue = {
  user: User;
  setUser: (user: User) => void;
  theme: "light" | "dark";
  toggleTheme: () => void;
};

// 1. Contextの型と実体を作る(初期値はnullにしておき、Provider外での誤用を検知する)
const AppContext = createContext<AppContextValue | null>(null);

// 2. 値を提供するProviderコンポーネントを作る
export function AppProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User>(null);
  const [theme, setTheme] = useState<"light" | "dark">("light");

  const value: AppContextValue = {
    user,
    setUser,
    theme,
    toggleTheme: () => setTheme((t) => (t === "light" ? "dark" : "light")),
  };

  return <AppContext.Provider value={value}>{children}</AppContext.Provider>;
}

// 3. 使う側が直接useContextを呼ばなくて済むよう、専用フックを用意するのが定番
export function useAppContext() {
  const ctx = useContext(AppContext);
  if (!ctx) {
    // Provider配下以外で使おうとしたら、原因不明のバグになる前に気づけるようにする
    throw new Error("useAppContext must be used within an AppProvider");
  }
  return ctx;
}
```

```tsx
// main.tsx (アプリ全体をAppProviderで包む)
import { AppProvider } from "./contexts/AppContext";

ReactDOM.createRoot(document.getElementById("root")!).render(
  <AppProvider>
    <App />
  </AppProvider>
);
```

```tsx
// 使う側のコンポーネント(どんなに深い階層でもOK)
import { useAppContext } from "../contexts/AppContext";

function Header() {
  const { user, theme, toggleTheme } = useAppContext();

  return (
    <header>
      <span>{user ? `${user.name}さん` : "ゲスト"}</span>
      <button onClick={toggleTheme}>テーマ切替({theme}）</button>
    </header>
  );
}
```

業務コードを読むときは、この`AppContext.tsx`のようなファイルを見つけたら、まず**「Providerが何を`value`として渡しているか」**を確認するのが読み方のコツです。そこにアプリ全体で共有されている状態の一覧が書かれています。

### 4-3. なぜこの形にするのか(propsのバケツリレー問題の再確認)

```
App
 └ Layout
    └ Sidebar
       └ UserMenu ← ここで user 情報を使いたい
```

Contextを使わない場合、`App`から`UserMenu`まで、間の`Layout`・`Sidebar`は自分では使わない`user`propsをただ中継するためだけに受け取る必要があります。これが「propsのバケツリレー(prop drilling)」です。ログインユーザー情報やテーマのように**アプリのほぼ全体で必要になる値**は、Contextで直接配ってしまう方がコードが簡潔になります。

逆に言うと、**1〜2階層だけの受け渡しでバケツリレーが問題にならない場合は、無理にContext化する必要はありません**。何でもContextに入れると「このコンポーネントが何に依存しているか」がコードを読むだけでは分からなくなる、というデメリットもあります。

---

## 5. `useNavigate`/`useLocation`とContextを組み合わせる典型例

業務コードでよく出てくる「ログインしていなければログイン画面に飛ばし、ログイン後は元いたページに戻す」というパターンで、ここまでの要素が全部組み合わさります。

```tsx
// 未ログインならログイン画面に飛ばすラッパーコンポーネント
function RequireAuth({ children }: { children: ReactNode }) {
  const { user } = useAppContext();   // Contextからログイン状態を取得
  const location = useLocation();      // 今いた場所を記録するために使う

  if (!user) {
    // ログイン後に戻ってこられるよう、今のURLをstateに乗せて渡す
    return <Navigate to="/login" state={{ from: location.pathname }} replace />;
  }

  return <>{children}</>;
}
```

```tsx
// ログイン成功後、元いたページに戻す
function LoginPage() {
  const navigate = useNavigate();
  const location = useLocation();
  const from = location.state?.from ?? "/"; // 渡されていなければトップへ

  async function handleLoginSuccess() {
    navigate(from, { replace: true });
  }
  // ...
}
```

読み解き方としては、「`state`で何が運ばれてきて、`useLocation`でそれをどう受け取り、`useNavigate`でどこに送り出しているか」を1つずつ追うと、複雑に見えるコードでも整理できます。

---

## 6. 読み方チェックリスト

業務コードで見慣れないコードに出会ったとき、以下を順番に確認すると理解しやすいです。

- [ ] `useNavigate`が出てきたら → 「どの処理の結果として、どこに遷移させようとしているか」を探す
- [ ] `navigate(path, { state: {...} })`が出てきたら → その`state`が遷移先のどこで`useLocation().state`として読まれているかをセットで探す
- [ ] `useLocation`が出てきたら → `.pathname`・`.search`・`.state`のどれを使っているかを確認する(用途が全く違う)
- [ ] `XxxContext`という名前のファイルを見つけたら → まず`Provider`の`value`に何が入っているかを見る(そこに共有されている状態の一覧がある)
- [ ] `useXxxContext`のようなフックが出てきたら → 対応する`XxxContext.tsx`を探し、そのフックが返す値の型を確認する

---

## 関連ドキュメント

- [front-end.md](front-end.md) — React基礎全般(useState、useEffect、Context・React Routerの入門部分は2-7・2-8)
- [CLAUDE.md](CLAUDE.md) — `front-end/`サンプルがMPA構成・SPAルーター不使用である方針とその理由
