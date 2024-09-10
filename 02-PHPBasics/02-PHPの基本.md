# 2. PHPの基本

## 2.1 変数
**変数**とは、「データの入れ物」のこと。

### 2.1.1 変数の宣言
以下に$msgという名前の変数を用意した上で、その中に「こんにちは、世界!」という文字を設定している。
```php
<?php
$msg = 'こんにちは、世界！';
print $msg;
```

### 2.1.2 変数の命名規則
PHPの命名規則は比較的自由であるが、それでも最低限の命名規則を知っておくことは無駄ではありません。

|No.|規則|良い例|悪い例|
|1|「$名前」の形式であること|$name, $msg|str, msg|
|2|名前の先頭は、任意の文字かアンダースコア(_)であること|$data, $_name|$123, $1data|
|3|名前の2文字目以降は、No.2に加えて数値を利用しても良い|$name_11, $_test10|$name-11|
|4|大文字、小文字は区別される|$val, $Val|-|

### 2.1.3 より良い識別子のためのルール
- 名前からデータの内容を類推できる
  - ○:$score, $birth ×：$m, $n
- 長すぎない、短すぎない
  - ○:$password, $name ×: $pw, $real_name_or_handle_name
- ローマ字での命名は避ける
  - ○:$name, $age ×: $namae, $nenrei
- 見た目に紛らわしくない
  - △: $tel/$Tel , $user/$usr
- 記法を統一する
  - △: $mailAddress/$mail_address/$MailAddress
- 予約語は利用しない
  - ×: $if, $for

#### 名前の記法ルール
![命名規則](https://github.com/iruma-tea/selfphp/wiki/assets/02-PHPBasics/NamingConventions.png)

#### 主な予約語
![予約語](https://github.com/iruma-tea/selfphp/wiki/assets/02-PHPBasics/ReservedWords.png)

### 2.1.4 補足 可変変数
**可変変数**とは、「変数名を変数の値によって決める」ことができる変数の事を言う。   
先頭に「$」マークを2つ重ねることで変数名を別の変数の値で動的に決定する。   
```PHP
<?php
$x = 'title';
$title = 'PHP: Hypertext Preprocessor';
print $$x; // 結果：PHP:
```

## 2.2 定数
入れ物と中身がワンセットになっていて、途中で中身を変更できない入れ物のことを**定数**と言う。

### 2.2.1 定数の基本
```php
[構文] const命令

const 定数名 = 値;
```
```php
<?php
const TAX = 1.1;
$price = 1000;
$sum = $price * TAX;
print $sum; //結果: 1100 

```
### 2.2.2 定数のルール
- 名前の先頭に「$」はつけない。
- 名前は、PHPで意味を持つ予約語でないこと。
- すべて大文字で命令する。
- 利用できる型は限定される。

### 2.2.3 define関数
定数は(const以外にも)defineで定義してもかまわない。
```php
define('TAX', 1.1);
```

#### const/defineの相違点
![const/defineの相違点](https://github.com/iruma-tea/selfphp/wiki/assets/02-PHPBasics/const_define.png)

### 2.2.4 定義済みの定数
PHPには最初から用意されている(定義済みの)定数が用意されている。定義済みの定数は無条件に利用可能。

#### 主な定義済みの定数
![主な定義済みの定数](https://github.com/iruma-tea/selfphp/wiki/assets/02-PHPBasics/PredefinedConstants.png)

## 2.3 データ型
PHPはデータ型に対して寛容。変数の方が中身に応じて自動的に形を変えてくれる。    
**動的型付け言語**である。

・PHPで利用できる主なデータ型
![データ型](https://github.com/iruma-tea/selfphp/wiki/assets/02-PHPBasics/DataTypes.png)

## 2.4 配列

## 2.5 型の相互変換