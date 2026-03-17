# 第2章　語彙層（Lexical Layer）

本章では、この言語で使用される**語彙項目**を定義する。

ここで扱うのは

* 語の種類
* 各語が持つ語彙情報
* 語彙項目の基本的な役割

である。

本章では**構文生成や意味解釈の規則は扱わない**。
それらは後の章で定義する。

また、本章では**まだ設計が確定していない部分も存在する**。
その場合は推測を行わず、未定であることを明記する。

---

# 2.1 語彙項目の種類

この言語で現在想定されている語彙項目は次の通りである。

* `noun`
* `verb`
* `adverb`
* `case`
* `marker`

これらはすべて**辞書に登録される語彙単位**であり、
構文構造（Struct）とは区別される。

---

# 2.2 noun

`noun` は対象や概念を表す語彙である。

例：

```text
flower
movie
person
book
city
```

`noun` は構文生成の際、`Entity` を構築するための基礎要素となる。

概念的には次の関係がある。

```
noun → Entity
```

ただし、この対応は単純な1対1ではない。
`Entity` は `Constraint` を持つことができるため、
`noun` はその**中心語（head）**として機能する。

また意味論的には、`noun` はしばしば**集合的な概念**を表す。
しかし、本書では `Entity` と `EntitySet` を区別せず扱うため、
語彙レベルでは特別な区別を設けない。

---

# 2.3 verb

`verb` は動作または状態を表す語彙である。

例：

```text
see
eat
run
exist
be
```

`verb` は構文生成の際、`Action` を構築するために使用される。

概念的には次の関係がある。

```
verb → Action
```

---

## 2.3.1 verb signature

各 `verb` は語彙情報として **signature** を持つ。

`signature` は、その `verb` が本来的に取りうる
Argument の役割を示す。

例：

```
see(A, P)
```

この例では

```
A = agent
P = patient
```

を表す。

ただし、この signature の表現形式や
Role の体系はまだ完全には確定していない。

現時点では

* Role 名の体系
* signature の厳密な形式
* Role と case の関係

は**未定である**。

これらは後の章で定義される予定である。

---

# 2.4 adverb

`adverb` は `Action` を修飾する語彙である。

例：

```
quickly
carefully
slowly
suddenly
```

`adverb` は構文生成の際に `Modifier` を構築する。

概念的には次の関係がある。

```
adverb → Modifier
```

`Modifier` は `Action` の性質や様態を限定する。

---

# 2.5 case

`case` は `Argument` の役割を示す語彙である。

例：

```
-A
-P
-L
```

これらは典型的には

```
agent
patient
location
```

のような意味役割と対応する。

しかし、次の点はまだ確定していない。

* `case` が独立した語彙カテゴリか
* `marker` の一種として扱うか
* `case` と `Role` の対応関係
* `case` の体系

そのため、本章では `case` を**仮の語彙カテゴリ**として扱う。

これらの設計は後の章で確定される。

---

# 2.6 marker

`marker` は文法機能を示す語彙である。

例として想定されているものには次がある。

* Topic マーカー
* 名詞化マーカー
* 構文境界マーカー

ただし、`marker` の体系はまだ確定していない。

特に次の点は未定である。

* `case` と `marker` の関係
* Topic マーカーの具体的な形式
* 名詞化マーカーの仕様

したがって本章では
`marker` を**暫定的な語彙カテゴリ**として扱う。

---

# 2.7 Auxiliary verb

`Auxiliary` は `verb` 由来の語彙である。

これらは通常の `verb` とは異なり、
`State` または `Event` を拡張する役割を持つ。

想定される機能には次がある。

* tense
* aspect
* modality
* focus

ただし

* Auxiliary の語彙体系
* Auxiliary と `verb` の境界
* 文法的位置

はまだ確定していない。

そのため、本章では
**Auxiliary を独立した語彙カテゴリとして定義しない。**

`Auxiliary` は現時点では
**特定用途の verb** として扱う。

---

# 2.8 本章で確定していること

本章で確定している事項は次の通りである。

* `noun` は `Entity` の中心語となる
* `verb` は `Action` を構築する
* `adverb` は `Modifier` を構築する
* `verb` は `signature` を持つ

---

# 2.9 本章で未確定の事項

次の事項は現時点では**未確定**である。

* Role の体系
* verb signature の厳密形式
* `case` と `marker` の関係
* `case` の体系
* Auxiliary の語彙体系
* 名詞化 marker の仕様
* Topic marker の仕様

これらは後の章で定義される。
