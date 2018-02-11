文字列操作でよく使われる構文の備忘です。個人的によく使用する言語やデータ型ごとにまとめます。

- **言語やデータ型**
  1. JavaScript


# 1. JavaScript

## ゼロ埋め

桁数に応じて埋めたい文字を結合しないといけないのが面倒・・。

```js
("0"+a).slice(-2)
```

# ABAP

```abap
* CODE #1
SHIFT ldf_var BY 10 - strlen( ldf_var ) PLACES RIGHT.
OVERLAY ldf_var WITH '0000000000'.

* CODE #2
WRITE '80' TO var RIGHT-JUSTIFIED.
TRANSLATE var USING ' 0'.
```

ALV
Field catalog table with LZERO field as X.
http://scn.sap.com/thread/1050103


　配列やリストのようなデータ構造でよく使われる操作の構文の備忘です。個人的によく使用する言語やデータ型ごとにまとめます。

- **言語やデータ型**
  1. PHP Laravel IlluminateCollection


# 1. PHP Laravel IlluminateCollection

## 1. 要素の個数を得る

とりあえず個数を得られればfor文で配列を走査できる。

$collection->count();

## 2. 繰り返し構文

配列の要素ごとに添字と値を参照したい場合は繰り返し構文。

無名関数であるため、関数の外のローカル変数を参照できない。foreachでいい。

```php:IlluminateCollection
$collection->each(function ($item, $key) {
    //
});
```

## 指定した値が配列に存在しているかを調べる

```php
$collection = collect(['name' => 'Desk', 'price' => 100]);
$collection->contains('Desk'); // true
```

## 指定した添字が配列に存在しているかを調べる

```
$collection = collect(['account_id' => 1, 'product' => 'Desk']);
$collection->has('email');
// false
```

## 添字を指定して値を得る

```
$collection = collect(['name' => 'taylor', 'framework' => 'laravel']);
$value = $collection->get('name');
// taylor
```

## 値を指定して添字を得る

```
$collection = collect([2, 4, 6, 8]);
$collection->search(4);
// 1
```
