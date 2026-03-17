# 第4章　意味層（Semantics）

本章では、これまで定義された構造体が**どのような意味的役割を持つか**を定義する。

本章で扱う内容は次の通りである。

* 各 Struct の意味的役割
* 構造と意味の基本的な対応
* 文の意味の基本構造

ただし、本章では意味論の詳細体系をすべて確定させることは目的としない。
意味の体系には未確定の部分も存在するため、その場合は未定であることを明示する。

---

# 4.1 意味構造の基本原理

この文法では、文の意味は基本的に次の構造を持つ。

```text
Topic + State
```

これは

> Topic について State を述べる

という意味構造を表す。

したがって、文の意味は次の二層構造として理解できる。

```text
説明対象
説明内容
```

これを文法構造に対応させると次のようになる。

```text
Topic
State
```

---

# 4.2 Entity の意味

`Entity` は対象を表す。

意味論的には、`Entity` はしばしば**対象集合**として解釈される。

例：

```text
flower
person
movie
```

これらは単一の個体を指す場合もあれば、
ある種類の対象集合を指す場合もある。

ただし、本書では `Entity` と `EntitySet` を構文上区別しない。
そのため、意味論的な解釈の詳細は本章では完全には定義しない。

---

# 4.3 Constraint の意味

`Constraint` は `Entity` を限定する条件である。

```text
Constraint
  state : State
```

意味論的には、`Constraint` は
ある `Entity` の集合を絞り込む条件として働く。

概念的には次のように理解できる。

```text
Constraint(EntitySet) → EntitySet
```

例：

```text
[see movie] person
```

これは概念的には

> 映画を見る人

のような限定を表す。

ただし、

* `Constraint` の厳密な意味形式
* 複数 Constraint の合成
* Constraint のスコープ

はまだ完全には定義されていない。

---

# 4.4 Action の意味

`Action` は `verb` の意味を構文上で扱うための構造である。

`Action` 自体は出来事や状態の意味を直接表すものではなく、
**意味の中心となる述語**を表す。

意味論的には

```text
Action → predicate
```

として理解できる。

---

# 4.5 Argument の意味

`Argument` は `Action` に関与する対象を表す。

```text
Argument
  value
  case
```

意味論的には、`Argument` は述語の**参加者**を表す。

例：

```text
Hanako-A
movie-P
```

これは概念的には

```text
agent(Hanako)
patient(movie)
```

のような関係に対応する。

ただし

* Role の体系
* Role と case の関係

はまだ確定していない。

---

# 4.6 State の意味

`State` は状態または動作の**説明構造**である。

```text
State
  action
  arguments
```

意味論的には

```text
predicate(arguments)
```

の形を持つ。

例：

```text
movie-P see
```

これは

> 映画を見る

という説明構造を表す。

重要な点は、`State` は

* 事実を断定するものではない
* Topic を持たない

ということである。

`State` は単独で存在できる**説明単位**である。

---

# 4.7 Event の意味

`Event` は出来事の切り取りを表す。

```text
Event
  action
  arguments
```

意味論的には

```text
occur(predicate(arguments))
```

のような概念に対応する。

例：

```text
Hanako-A movie-P see
```

これは

> 花子が映画を見る出来事

を表す。

ここで重要なのは、

```text
State
Event
```

は**同じ構造を持つが意味が異なる**ことである。

整理すると次のようになる。

| 構造    | 意味   |
| ----- | ---- |
| State | 説明構造 |
| Event | 出来事  |

---

# 4.8 Topic の意味

`Topic` は文の説明対象を表す。

```text
Topic
  entity
```

意味論的には

```text
about(Entity)
```

に近い役割を持つ。

つまり

```text
Topic + State
```

は

> Entity について State を述べる

という意味になる。

---

# 4.9 Sentence の意味

`Sentence` は文の意味単位である。

```text
Sentence
  topic
  state
```

意味論的には次の形になる。

```text
about(topic.entity, state)
```

例：

```text
Hanako-T movie-P see
```

これは

> 花子について言うと、映画を見る

という意味構造を持つ。

---

# 4.10 NominalizedEvent の意味

`NominalizedEvent` は `Event` を名詞として扱う構造である。

```text
NominalizedEvent
  event
```

意味論的には

```text
entity_of(event)
```

のような解釈になる。

例：

> 花子が映画を見ること

ただし

* 名詞化の意味範囲
* 名詞化 marker の体系

はまだ確定していない。

---

# 4.11 本章で確定していること

本章で確定している事項は次の通りである。

* `Entity` は対象を表す
* `Constraint` は Entity を限定する
* `Action` は述語を表す
* `Argument` は述語の参加者を表す
* `State` は説明構造
* `Event` は出来事
* `Sentence = Topic + State`

---

# 4.12 本章で未確定の事項

次の事項は現時点では未確定である。

* Role の体系
* Role と case の対応
* Constraint の意味合成
* Modifier の意味スコープ
* 時制体系
* 相（aspect）
* モダリティ
* フォーカス

これらは後の章で扱われる予定である。
