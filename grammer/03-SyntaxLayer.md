# 第3章　構文層（Syntax Layer）

本章では、語彙項目から構造体を構築するための**構文生成規則**を定義する。

ここで扱うのは次の内容である。

* 語彙項目から Struct を生成する方法
* Struct 同士の結合規則
* 文を構築する基本的手順

ただし、本章では**意味解釈の詳細は扱わない**。
意味の体系は後の章で定義される。

また、本章では未確定の仕様が含まれる場合がある。
その場合は推測を行わず、未定であることを明示する。

---

# 3.1 構文生成の基本方針

この文法では、文は次の段階を経て構築される。

```text
語彙
↓
構造体
↓
文
```

より具体的には次の流れを想定する。

```text
noun → Entity
verb → Action
Entity + case → Argument
Action + Arguments → State / Event
Entity + marker → Topic
Topic + State → Sentence
```

ただし、この流れは**概念的な構文生成の順序**を示すものであり、
実際の処理順序を厳密に規定するものではない。

---

# 3.2 Entity の構築

`Entity` は `noun` を基礎として構築される。

基本構造は次の通りである。

```text
Entity
  noun : noun
  constraints : List<Constraint>
```

最も単純な `Entity` は次のように構築される。

```text
Entity(noun)
```

例：

```text
flower
movie
person
```

また、`Entity` は `Constraint` を持つことができる。

```text
Entity
  noun
  constraints
```

ただし、`Constraint` がどのように構文的に生成されるかの詳細は
本章では完全には定義しない。

---

# 3.3 Constraint の適用

`Constraint` は `Entity` を限定するための構造である。

```text
Constraint
  state : State
```

構文的には、`Constraint` は `State` を内部に持つ。

概念的には次のように理解できる。

```text
Entity + Constraint → Entity
```

例：

```text
[see movie] person
```

このように、ある `State` が `Entity` を限定する場合がある。

ただし、

* `Constraint` の具体的な構文位置
* 連体修飾の体系
* `Constraint` の結合順序

はまだ完全には確定していない。

これらは後の章で定義される。

---

# 3.4 Action の構築

`Action` は `verb` から構築される。

```text
Action
  verb : verb
  modifiers : List<Modifier>
```

最も単純な `Action` は次のようになる。

```text
Action(verb)
```

例：

```text
see
eat
run
```

また、`Action` は `Modifier` を持つことができる。

```text
Action
  verb
  modifiers
```

---

# 3.5 Modifier の適用

`Modifier` は `Action` を修飾する。

```text
Modifier
  adverb : adverb
```

概念的には次の関係がある。

```text
Action + Modifier → Action
```

例：

```text
quickly run
carefully see
```

ただし、

* Modifier の適用順序
* Modifier のスコープ
* Modifier の多重適用

はまだ完全には定義されていない。

---

# 3.6 Argument の構築

`Argument` は次の構造を持つ。

```text
Argument
  value : Entity | NominalizedEvent
  case : case
```

構文的には次の形で構築される。

```text
Entity + case → Argument
```

例：

```text
Hanako-A
movie-P
theater-L
```

ここで

* `A`
* `P`
* `L`

は `case` を表す。

ただし、

* `case` の体系
* `case` と `Role` の対応関係
* `Argument` の順序

はまだ確定していない。

---

# 3.7 State の構築

`State` は `Action` と `Argument` から構築される。

```text
State
  action : Action
  arguments : List<Argument>
  auxiliaries : List<Auxiliary>
```

概念的には次の関係がある。

```text
Action + Arguments → State
```

例：

```text
movie-P see
```

これは

> 映画を見る

という説明構造を表す。

ここで重要なのは、`State` は**Topic を内部に持たない**ことである。

---

# 3.8 Event の構築

`Event` は出来事の切り取りを表す構造である。

```text
Event
  action
  arguments
  auxiliaries
```

`State` と `Event` は同じ構造を持つが、
意味上の役割が異なる。

例：

```text
Hanako-A movie-P see
```

これは出来事としての

> 花子が映画を見る

を表す。

ただし、`State` と `Event` の**構文的な区別方法**は
現時点では完全には定義されていない。

この区別は意味層で扱われる予定である。

---

# 3.9 Topic の構築

`Topic` は次の構造を持つ。

```text
Topic
  entity : Entity
  marker : marker
```

構文的には次の形で構築される。

```text
Entity + marker → Topic
```

例（概念例）：

```text
Hanako-T
```

ただし、

* Topic marker の体系
* Topic と Argument の関係
* Topic の省略規則

はまだ確定していない。

---

# 3.10 Sentence の構築

`Sentence` は文を表す構造である。

```text
Sentence
  topic : Topic
  state : State
```

概念的には次の関係がある。

```text
Topic + State → Sentence
```

これは

> Topic について State を述べる

という構造である。

例：

```text
Hanako-T movie-P see
```

---

# 3.11 NominalizedEvent の構築

`NominalizedEvent` は `Event` を名詞化した構造である。

```text
NominalizedEvent
  event : Event
  marker : marker
```

概念的には次の関係がある。

```text
Event + marker → NominalizedEvent
```

ただし、

* 名詞化 marker の体系
* 名詞化の構文位置
* 名詞化の意味

はまだ確定していない。

---

# 3.12 本章で確定していること

本章で確定している事項は次の通りである。

* `noun` から `Entity` を構築する
* `verb` から `Action` を構築する
* `Entity + case → Argument`
* `Action + Arguments → State`
* `Sentence = Topic + State`

---

# 3.13 本章で未確定の事項

次の事項は現時点では未確定である。

* `Constraint` の具体的な構文規則
* Modifier の適用規則
* `case` の体系
* Argument の順序
* `State` と `Event` の構文区別
* Topic marker の体系
* 名詞化 marker の体系

これらは後の章で定義される。
