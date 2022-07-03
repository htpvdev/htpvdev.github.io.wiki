# JavaScript に関係する学習事項まとめ

## SPAとは？

Single Page Application の略。単一のページから遷移することなく様々な機能を果たせるもの。Reactとかで実装される？(GmailやFaceBookなど)

## Node.js

### npm系コマンドまとめ

- npm i パッケージ名

#### npm インストール

端末にTypeSctiptをグローバルインストールするコマンド（tscコマンドが使えるようになる）
`npm i -g typescript`

ディレクトリ配下のtsファイルをjsにコンパイルする際の設定ファイル（tsconfig.json）を作成するコマンド
`tsc --init`

tsファイルをjsにコンパイルするコマンド（同名のjsファイルが隣に作成される）
`tsc`

## TypeScriptの型指定

```
const arg: string = 'hello';
```

変数宣言の変数名の後に「 : 」をつけて型を指定できる。以下の型が指定できる。

- boolean
- number
- string
- null
- undefined

配列の内部の型は以下のように指定できる。

```
let listA: string[] = ['Red', 'Green', 'Blue'];
let listB: Array<string> = ['Red', 'Green', 'Blue'];
let listC: [string, number] = ['Yamada', 26];
```

オブジェクトは以下のように指定できる。

```
const obj: object = {'name': 'Yamada', 'age': 26};
```

## TypeScriptの型定義

参考：https://tech-blog.rakus.co.jp/entry/20201119/typescript

```
type Juice = 'Orange' | 'Apple' | 'Grape'
const juice: Juice = 'Cake'  // 'Orange', 'Apple', 'Grape'という文字列しか受け付けない

type Coffee =  'Cappuccino' | 'American'
// Juice型とCoffee型をくっつけてDrink型を生成する
type Drink = Juice | Coffee // => 'Orange' | 'Apple' | 'Grape' | 'Cappuccino' | 'American'
```

また、変数をreturnする際に、定義した型を指定することもできる。

```
function getUser(id: string): User {
  // data はany型
  const { data } = get(`https://example.com/user/${id}`)
  // `as 型名`で型アサーション 
  return data as User 
}
```






