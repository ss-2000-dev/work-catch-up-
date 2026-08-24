# MUI TextFieldの基礎とよく使うパターン

対象読者: MUI(Material UI)の`TextField`を初めて/なんとなく使っている初心者Webエンジニア向け。基本的な使い方と、業務で頻出する「入力値のバリデーション + エラーメッセージ表示 + ボタンの活性/非活性切り替え」パターンをサンプルコードとともに解説します。

このリポジトリの`front-end/`サンプルには`@mui/material`が依存関係として入っており、[PointsExchangeFieldPatternA1.tsx](front-end/src/components/PointsExchangeFieldPatternA1.tsx)で近いパターン(数値入力+バリデーション+ボタン活性化)を既に扱っています。この文書はそれをより基礎から、より一般的な形で解説するものです。

state管理は[CLAUDE.md](CLAUDE.md)の方針に合わせ、`useReducer`やフォームライブラリ(react-hook-form等)は使わず、すべて`useState`だけで完結させています。

---

## 1. TextFieldの基本: 「制御されたコンポーネント」であることを理解する

MUIの`TextField`は、Reactの世界で言う**制御されたコンポーネント(controlled component)**として使うのが基本です。「入力欄の値をReactのstateで管理し、入力欄はそのstateを表示しているだけ」という考え方です。

```tsx
import { useState } from "react";
import TextField from "@mui/material/TextField";

function SimpleTextField() {
  const [text, setText] = useState(""); // 入力値を持つstate

  return (
    <TextField
      label="名前"
      value={text} // ① stateの値を表示する
      onChange={(e) => setText(e.target.value)} // ② 入力されたらstateを更新する
    />
  );
}
```

- `value`: 今表示されている値。**必ず何らかのstateと紐付けます**
- `onChange`: 入力されるたびに呼ばれる関数。イベント`e`の`e.target.value`に入力後の文字列が入っています

`value`だけ指定して`onChange`を指定しないと、入力欄に何も打ち込めなくなります(値が常にstateの値に固定されるため)。この2つは必ずセットで使うと覚えてください。

---

## 2. よく使う基本props

```tsx
<TextField
  label="メールアドレス"          // 入力欄の上に浮かぶラベル
  placeholder="example@test.com" // 未入力時に薄く表示されるヒント
  value={email}
  onChange={(e) => setEmail(e.target.value)}
  fullWidth                       // 親要素の幅いっぱいに広げる(業務ではほぼ必須)
  variant="outlined"               // "outlined"(枠線) / "filled"(塗りつぶし) / "standard"(下線のみ)
  size="small"                     // "small" / "medium"(デフォルト)
  required                         // ラベルに * が付く(見た目だけで、実際の必須チェックは自分で書く必要がある)
  disabled                         // 入力不可にする
  multiline                        // 複数行入力(textareaのように使う)
  rows={4}                         // multiline時の表示行数
  type="password"                  // "password" / "email" / "tel" など。ブラウザ標準のinput type属性がそのまま渡る
/>
```

**注意: `required`は見た目(赤い`*`)がつくだけ**で、未入力のままでもフォーム送信を止めてはくれません。実際に「未入力なら送信させない」という制御は、この後説明するバリデーションとボタンの`disabled`制御で自分で実装する必要があります。

**注意: `type="number"`は業務ではあまり推奨されません。** ブラウザのネイティブ実装によって挙動(スピンボタンの有無、`e`や`+`の入力可否など)がバラつくためです。半角数字だけを入力させたい場合は、`type="text"`のまま`inputMode="numeric"`(スマホでのキーボード種別を数字にするだけ)を指定し、**実際の値のチェックは自前の正規表現バリデーションで行う**のが安全です。これは3章のサンプルで実践します。

---

## 3. エラー表示の基本: `error` と `helperText`

```tsx
<TextField
  label="メールアドレス"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
  error={!!errorMessage}                       // trueにすると枠線・ラベルが赤くなる
  helperText={errorMessage ?? "会社のメールアドレスを入力してください"} // 赤字のエラー文 or 通常のヒント文
/>
```

- `error`: `true`にすると入力欄全体が赤色になり、「今エラー状態である」という見た目になります
- `helperText`: 入力欄の下に出るテキスト。`error`が`true`のときは自動的に赤字で表示されます

**定番の書き方**: 「エラーメッセージがあればそれを、無ければ通常のヒント文を出す」という`errorMessage ?? "通常時のヒント"`という書き方がよく使われます。`error`propには`errorMessage`が`null`/`undefined`でなければ`true`になるよう`!!errorMessage`(bool変換)を渡すのが定石です。

---

## 4. 実践例: 半角数字11桁のみ許可し、正しくなるまでボタンを非活性にする

ここからが本題です。「半角数字ちょうど11桁のときだけ正しい入力とみなし、それ以外は`半角数字11桁で入力してください`というエラーを出し、正しい入力になるまでボタンを押せないようにする」というパターンを、フォームでよく出てくる典型として作ります(電話番号入力を例にしています)。

### 4-1. バリデーション関数を分離する

コンポーネントの中に直接if文を書いてもよいですが、[validatePointsExchange.ts](front-end/src/utils/validatePointsExchange.ts)と同じように、**「文字列を受け取って結果を返すだけの純粋な関数」として切り出す**と、見通しがよくテストもしやすくなります。

```ts
// validatePhoneNumber.ts
export const PHONE_NUMBER_LENGTH = 11;

export type PhoneNumberValidationResult = {
  isValid: boolean;
  // 未入力時はnull(何も入力していない段階でいきなりエラーを出さないため)
  errorMessage: string | null;
};

export function validatePhoneNumber(value: string): PhoneNumberValidationResult {
  if (value === "") {
    return { isValid: false, errorMessage: null };
  }

  const isHalfWidthDigitsOnly = /^[0-9]+$/.test(value);
  const isCorrectLength = value.length === PHONE_NUMBER_LENGTH;

  if (!isHalfWidthDigitsOnly || !isCorrectLength) {
    return {
      isValid: false,
      errorMessage: `半角数字${PHONE_NUMBER_LENGTH}桁で入力してください`,
    };
  }

  return { isValid: true, errorMessage: null };
}
```

- **未入力時は`errorMessage: null`にしている点がポイントです。** 画面を開いた瞬間から赤いエラーが出ているのはユーザー体験として好ましくないため、「まだ何も入力していない」と「入力したが間違っている」を区別しています
- 正規表現`/^[0-9]+$/`は「半角数字(0〜9)が1文字以上、それ以外の文字は含まない」という意味です。全角数字(`１２３`)や、`-`(ハイフン)が入っていても`false`になります

### 4-2. コンポーネント側: `useState`だけでボタンの活性/非活性を制御する

```tsx
// PhoneNumberField.tsx
import { useState } from "react";
import TextField from "@mui/material/TextField";
import Button from "@mui/material/Button";
import Box from "@mui/material/Box";
import { validatePhoneNumber, PHONE_NUMBER_LENGTH } from "./validatePhoneNumber";

export function PhoneNumberField() {
  const [phoneNumber, setPhoneNumber] = useState("");

  // レンダリングのたびに、今のphoneNumberから毎回バリデーション結果を計算する
  // (「正しい/正しくない」を別のstateとして持たないのがポイント。詳細は4-3参照)
  const { isValid, errorMessage } = validatePhoneNumber(phoneNumber);

  return (
    <Box>
      <TextField
        label="電話番号"
        fullWidth
        value={phoneNumber}
        onChange={(e) => setPhoneNumber(e.target.value)}
        error={!!errorMessage}
        helperText={errorMessage ?? "ハイフンなしの半角数字11桁で入力してください"}
        slotProps={{
          htmlInput: {
            inputMode: "numeric", // スマホで数字キーボードを出す(値の制限はしてくれない)
            maxLength: PHONE_NUMBER_LENGTH, // 12桁目以降を打てなくする入力補助(バリデーション省略はできない)
          },
        }}
      />

      <Button variant="contained" sx={{ mt: 2 }} disabled={!isValid}>
        送信する
      </Button>
    </Box>
  );
}
```

これで要件を満たします。

- 半角数字以外(全角、アルファベット、ハイフンなど)を含む、または11桁でない → `error`が`true`になり「半角数字11桁で入力してください」と表示され、ボタンは`disabled`
- ちょうど半角数字11桁 → エラーは消え、ボタンが押せるようになる
- 一度正しい状態になった後、入力を変更して再び条件を満たさなくなる → **`isValid`はその時点の`phoneNumber`から毎回再計算されるため、自動的にまた`disabled`に戻る**

### 4-3. なぜこれで「正しい状態→間違った状態」に戻したときも自動でボタンが非活性に戻るのか

ここが今回の要件で一番重要な設計判断です。**「ボタンを押せるかどうか」を専用のstateとして別に持たない**のがポイントです。

```tsx
// ❌ やりがちだが避けたい書き方
const [phoneNumber, setPhoneNumber] = useState("");
const [isButtonEnabled, setIsButtonEnabled] = useState(false); // 「押せるか」を別のstateにしてしまう

function handleChange(e) {
  const value = e.target.value;
  setPhoneNumber(value);

  if (/^[0-9]{11}$/.test(value)) {
    setIsButtonEnabled(true);
  }
  // else節で setIsButtonEnabled(false) を書き忘れると、
  // 一度正しい入力をした後に間違った値に変えても、ボタンが有効なままになってしまう
}
```

このように「状態が正しいかどうか」を**別のstateとして手動で更新する**書き方は、更新し忘れ(特に「間違った状態に戻すときの`else`」)によるバグの温床になります。

```tsx
// ✅ 推奨: 「正しいかどうか」は保存せず、今の入力値から毎回計算する
const [phoneNumber, setPhoneNumber] = useState("");
const { isValid } = validatePhoneNumber(phoneNumber); // レンダリングのたびに再計算される

// disabled={!isValid} は常に「今のphoneNumberに対する正しい答え」になる
```

Reactでは、**「他のstateから計算できる値は、それ自体をstateにしない」**のが基本原則です(公式ドキュメントでは"derived state"を避けると表現されます)。`isValid`は`phoneNumber`から一意に決まる値なので、`phoneNumber`さえstateにしておけば、`isValid`はレンダリングのたびに関数呼び出しで求めれば十分です。これにより、「更新し忘れて古い状態のボタンが残る」というバグ自体が原理的に起こらなくなります。

---

## 5. その他よく使うパターン

### 5-1. パスワード用の表示/非表示切り替え

```tsx
import { useState } from "react";
import TextField from "@mui/material/TextField";
import IconButton from "@mui/material/IconButton";
import InputAdornment from "@mui/material/InputAdornment";
import Visibility from "@mui/icons-material/Visibility";
import VisibilityOff from "@mui/icons-material/VisibilityOff";

function PasswordField() {
  const [password, setPassword] = useState("");
  const [showPassword, setShowPassword] = useState(false);

  return (
    <TextField
      label="パスワード"
      type={showPassword ? "text" : "password"}
      value={password}
      onChange={(e) => setPassword(e.target.value)}
      slotProps={{
        input: {
          endAdornment: (
            <InputAdornment position="end">
              <IconButton onClick={() => setShowPassword((prev) => !prev)}>
                {showPassword ? <VisibilityOff /> : <Visibility />}
              </IconButton>
            </InputAdornment>
          ),
        },
      }}
    />
  );
}
```

`InputAdornment`は、入力欄の前後(`position="start"` / `"end"`)にアイコンや単位(円、kg等)を差し込むための部品です。

### 5-2. 複数の項目をまとめてバリデーションし、1つでもエラーがあればボタンを非活性にする

```tsx
function SignupForm() {
  const [email, setEmail] = useState("");
  const [phoneNumber, setPhoneNumber] = useState("");

  const emailResult = validateEmail(email);
  const phoneResult = validatePhoneNumber(phoneNumber);

  // どれか1つでも無効なら送信不可、という考え方
  const canSubmit = emailResult.isValid && phoneResult.isValid;

  return (
    <Box>
      <TextField
        label="メールアドレス"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        error={!!emailResult.errorMessage}
        helperText={emailResult.errorMessage}
      />
      <TextField
        label="電話番号"
        value={phoneNumber}
        onChange={(e) => setPhoneNumber(e.target.value)}
        error={!!phoneResult.errorMessage}
        helperText={phoneResult.errorMessage}
      />
      <Button disabled={!canSubmit}>登録する</Button>
    </Box>
  );
}
```

項目数が増えてきても考え方は同じで、「各項目のバリデーション結果を`&&`でまとめる」だけでボタンの活性/非活性を制御できます。項目数が非常に多いフォームでは`react-hook-form`のようなライブラリを使うこともありますが、[CLAUDE.md](CLAUDE.md)の方針通りこの規模であれば`useState`の組み合わせで十分です。

---

## 6. チェックリスト

- [ ] `TextField`には必ず`value`と`onChange`をセットで渡している(片方だけになっていないか)
- [ ] 未入力の初期状態でいきなり赤いエラーが出ていないか(バリデーション関数側で空文字を特別扱いしているか)
- [ ] `error`propには`!!errorMessage`のようにbool値を渡しているか(文字列や`null`をそのまま渡すとTypeScriptの型エラーになる)
- [ ] ボタンの活性/非活性を、専用のstateで手動管理していないか(現在の入力値から毎回計算する形になっているか)
- [ ] `type="number"`を安易に使っていないか(`text` + `inputMode` + 自前バリデーションで代替できないか検討したか)

---

## 関連ドキュメント

- [front-end.md](front-end.md) — `useState`の基本、制御されたコンポーネントの考え方
- [front-end/src/components/PointsExchangeFieldPatternA1.tsx](front-end/src/components/PointsExchangeFieldPatternA1.tsx) — 実際に動くサンプル(数値入力+バリデーション+確認ボタンの活性化)
- [front-end/src/utils/validatePointsExchange.ts](front-end/src/utils/validatePointsExchange.ts) — バリデーション関数を分離する書き方の実例
