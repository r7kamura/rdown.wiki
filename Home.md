# Glossary

I'll describe the information found in analyzing the soruce of Ruby reference manual here in the form of Jglossary in Japanese.

## ページ

1つのファイルで扱われる単位をページと呼ぶことにする。

ページには、次の順序で情報が記載される。

- カテゴリ
- Require
- サブライブラリ
- クラス

## カテゴリ

ページを分類する用途でカテゴリという単位が使われている。

ページのソースコード冒頭布巾で行頭に `category` ディレクティブを利用して宣言される。

次の例のように使われる。

```
category I/O

IO のノンブロックモードを扱うライブラリです。
```

## Require

未調査の概念。

## サブライブラリ

ページのソースコード冒頭布巾で行頭に `sublibrary` ディレクティブを利用して宣言される。

現状ほぼ使われていない。2020年11月22日時点で二箇所利用されている。

次の例のように使われる。

```
category Development

sublibrary minitest/autorun

ユニットテストを行うためのライブラリです。
```

## クラス

次の構成要素のいずれかを示す概念である。

- class
- module
- object
- reopen
- redefine

次の例のように使われる。

```
= class Array < Object
include Enumerable

配列クラスです。
```