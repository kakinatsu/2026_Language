# 第1章　基本方針・用語・記法

本章では、この言語を記述するための最も基本的な前提、用語、記法を定義する。
本章の目的は、後続の文法説明に先立って、**何が語彙で、何が構文上の構造で、何が意味上の役割か**を明確にすることである。

この章では、未確定の理論や将来の拡張案は扱わない。
現時点で合意されている内容のみを記述する。

---

## 1.1 この言語の基本思想

この言語は、**何かについて、ある状態や動作を述べる**ことを文の中心に置く。

文の基本構造は次の通りである。

```text
Sentence = Topic + State
```

ここで、

* `Topic` は説明対象
* `State` はその対象について述べられる状態または動作の記述

を表す。

この言語では、出来事をそのまま切り取る構造も存在する。
そのため、次の二つを明確に区別する。

* `State`
  状態や動作を表す説明構造
* `Event`
  現実に起こった出来事の切り取り

この二つは**意味上の役割が異なる**。
また、両者は直接の派生関係としては扱わない。
ただし、同じ事象を異なる見方で表しているものとして理解する。

---

## 1.2 命名規則

この文法では、語彙項目と構文上の構造体を明確に区別するため、命名規則を固定する。

### 語彙項目

語彙項目は **snake_case** で表記する。

例：

```text
noun
verb
case
marker
adverb
```

### 構造体

構文・意味上の構造体は **PascalCase** で表記する。

例：

```text
Entity
Action
Argument
State
Event
Sentence
```

### 関数

文法操作や意味操作を表す関数は **snake_case** で表記する。

例：

```text
lift_noun
apply_case
apply_modifier
make_sentence
```

---

## 1.3 語彙項目（プリミティブ）

この言語で基本的に扱う語彙項目は次の通りである。

| 語彙項目     | 役割                      |
| -------- | ----------------------- |
| `noun`   | モノや概念を表す語彙              |
| `verb`   | 動作または状態を表す語彙            |
| `adverb` | Action を修飾する語彙          |
| `case`   | Argument の役割を示す語彙       |
| `marker` | Topic 化や名詞化などの文法機能を示す語彙 |

これらは辞書に登録される**語彙レベルの要素**であり、Struct ではない。

---

## 1.4 verb と signature

各 `verb` は語彙情報として **signature** を持つ。

`signature` は、その `verb` が本来的に取りうる Argument の型を示す。

例：

```text
see(A, P)
```

この例では、

* `A` = agent
* `P` = patient / perceived object

を表す。

ここで重要なのは、`signature` は**語彙情報**であって、Struct ではないという点である。
また、`verb` は必要に応じてオーバーロードを持つことができる。

---

## 1.5 構造体（Struct）一覧

現時点で採用する Struct は次の通りである。

| Struct             | 役割                          |
| ------------------ | --------------------------- |
| `Entity`           | 対象を表す構造                     |
| `Action`           | `verb` の統語的実体               |
| `Argument`         | `Entity + case` の組          |
| `State`            | 状態または動作の説明構造                |
| `Event`            | 出来事の切り取り                    |
| `Constraint`       | `Entity` を限定する条件            |
| `Modifier`         | `Action` を修飾する要素            |
| `Auxiliary`        | `State` または `Event` を拡張する要素 |
| `Topic`            | 文の説明対象                      |
| `Sentence`         | 文                           |
| `NominalizedEvent` | 名詞化された `Event`              |

この一覧は、現時点での**文法記述に必要な最小セット**である。

---

## 1.6 Entity

`Entity` は、モノや対象を表す構造である。

```text
Entity
  noun : noun
  constraints : List<Constraint>
```

ここで `Entity` は、実用上は名詞句的な構造を表す。
厳密な意味論では `Entity` と `EntitySet` を区別したほうがよい場合があるが、本書では過剰な複雑化を避けるため、原則として `Entity` に統合して扱う。

ただし、その名残として `Constraint` は明示的に保持する。
これは `Constraint` が意味上、**対象集合を絞り込む条件**として重要だからである。

---

## 1.7 Action

`Action` は、`verb` を文法構造として使用するための Struct である。

```text
Action
  verb : verb
  modifiers : List<Modifier>
```

ここで `Action` は、`verb` の統語的な実体である。
`verb` 自体は語彙項目であり、`Action` はそれを文法の中で扱うための構造体である。

---

## 1.8 Argument

`Argument` は、`Action` の参加者を表す構造である。

```text
Argument
  value : Entity | NominalizedEvent
  case : case
```

概念的には次のように理解できる。

```text
Argument = Entity + case
```

例：

```text
Hanako-A
movie-P
theater-L
```

`Argument` は、`Action` に関与する対象を表す。
また、`Argument` には意味上、

* `verb` の本質的な意味構造に含まれるもの
* 状況を追加するもの

の区別がありうるが、この区別の厳密な体系化は後の章で扱う。

---

## 1.9 State

`State` は、この言語の中心的な構造である。

```text
State
  action : Action
  arguments : List<Argument>
  auxiliaries : List<Auxiliary>
```

概念的には、

```text
State = Action(Arguments)
```

と理解できる。

ただし `State` は単なる項構造の不完全形ではない。
`State` はそれ自体で、**状態や動作の説明構造**として意味を持つ。

例：

```text
movie-P see
```

これは `Event` ではなく `State` であり、

> 映画を見る

という説明構造を表す。

重要なのは、`State` は **Topic を内部に持たない**という点である。
`State` は単体で成立する説明構造であり、`Topic` は `Sentence` のレベルで外部から与えられる。

---

## 1.10 Event

`Event` は、現実に起こった出来事の切り取りを表す構造である。

```text
Event
  action : Action
  arguments : List<Argument>
  auxiliaries : List<Auxiliary>
```

例：

```text
Hanako-A movie-P see
```

これは

> 花子が映画を見た

という出来事の切り取りである。

### 重要

`State` と `Event` は**同じ Struct 形を持つが、意味上の役割は異なる。**

* `State` = 説明構造
* `Event` = 事実構造

この違いは本書全体を通して常に維持する。

---

## 1.11 Constraint

`Constraint` は、`Entity` を限定するための条件である。

```text
Constraint
  state : State
```

`Constraint` は意味上、`Entity` を絞り込む役割を持つ。
形式的には `State` を中身として持つが、用途が異なるため独立した Struct として保持する。

例：

```text
movie-P see
```

という `State` は、

* `Sentence` に入れば説明になる
* `Constraint` として `Entity` に付けば限定になる

この言語では、`Constraint` と `Sentence` はどちらも `State` を使うが、

* `Sentence` は対象を説明する
* `Constraint` は対象を限定する

という違いがある。

---

## 1.12 Modifier

`Modifier` は `Action` を修飾する構造である。

```text
Modifier
  adverb : adverb
```

`Modifier` は `Action` の性質を限定する。

例：

* 速く走る
* 慎重に見る

のような構造に対応する。

---

## 1.13 Auxiliary

`Auxiliary` は `State` または `Event` を拡張する構造である。

```text
Auxiliary
  verb : verb
  category : AuxiliaryCategory
```

```text
AuxiliaryCategory
  tense
  aspect
  modality
  focus
```

`Auxiliary` は、時制・相・法・focus などを与える。
また、`Auxiliary` も本質的には `verb` 由来である。

---

## 1.14 Topic

`Topic` は `Sentence` における説明対象である。

```text
Topic
  entity : Entity
  marker : marker
```

`Topic` は `State` の内部要素ではない。
`Topic` は `Sentence` のレベルで外部から与えられる。

ただし、実際の自然な文では、`Topic` の `Entity` は `State` の `Action` が取りうる Argument と強く関係することが多い。

---

## 1.15 Sentence

`Sentence` は文を表す構造である。

```text
Sentence
  topic : Topic
  state : State
```

概念的には、

```text
Sentence = Topic + State
```

である。

`Sentence` は、

> Topic について State を述べる

構造として理解される。

---

## 1.16 NominalizedEvent

`NominalizedEvent` は名詞化された `Event` である。

```text
NominalizedEvent
  event : Event
  marker : marker
```

これは `Argument` の `value` として使用できる。

---

## 1.17 基本関係のまとめ

ここまでの Struct の関係を簡潔に書くと次のようになる。

```text
Sentence
 ├ Topic
 └ State
      ├ Action
      └ Arguments
```

```text
Entity
 ├ noun
 └ constraints : List<Constraint>
```

```text
Constraint
  state : State
```

また、`State` と `Event` については次を常に守る。

> `State` と `Event` は同じ Struct 形を持つが、意味上の役割は異なる。

---

## 1.18 この章で確定したこと

本章で確定した事項は次の通りである。

1. 文法書の命名規則
2. プリミティブ一覧
3. `verb` と `signature` の関係
4. 採用する Struct 一覧
5. `Sentence = Topic + State`
6. `State = Action(Arguments)` の基本理解
7. `State` と `Event` の意味的区別
8. `Constraint` を独立 Struct として残すこと
