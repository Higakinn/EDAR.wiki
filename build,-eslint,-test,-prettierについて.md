## TypeScriptのコンパイル
コンテナ内にて
```
$ yarn build
```

を実行することで
ソースコード`/src`の内容がjavascriptにコンパイルされて`/build`に結果が保存される。
ソースコードと結果の格納場所の設定は`tsconfig.json`にて行う。

- [参考](https://ja.reactjs.org/docs/static-type-checking.html#typescript)

## eslintの実行について
eslintでは、コードにバグがないかを検証するためのツールである。
コンテナ内にて

```
$ yarn eslint . --ext .tsx --ext .ts
```

を実行

`--ext .tsx`  , `--ext .ts`　は拡張子が"ts","tsx"のものだけをeslintにかける。



- [参考1](https://qiita.com/jonakp/items/7d9f47c613c16cbf95aa)  
- [参考2](https://qiita.com/mysticatea/items/0931a7d910fcb91733ee)

## テストの実行について

コンテナ内にて
```
$ yarn test
```
を実行

## Prettier（コード自動整形）の実行について
　Prettierはコードに統一性を持たせるための自動整形ツールである。
コンテナ内にて

```
$ yarn format
```

を実行
`./src/edar/src`内の`ts`,`tsx`拡張子が自動整形される

