# Grammar Dependency Map

本資料は、現時点で**確定している仕様のみ**を依存関係図として整理するためのものである。

未確定の仕様は図に埋め込まず、末尾で別途列挙する。
この方針により、確定事項と未確定事項を明確に分離する。

---

## 1. 章間の依存関係

```mermaid
flowchart TD
    Basic["第1章 基本方針・用語・記法"] --> Lex["第2章 語彙層"]
    Basic --> Syn["第3章 構文層"]
    Basic --> Sem["第4章 意味層"]
    Basic --> Info["第5章 情報構造"]
    Lex --> Syn
    Syn --> Sem
    Sem --> Info
    Syn --> Ext["第6章 拡張構造"]
    Sem --> Ext
    Info --> Ext
```

本図は、章どうしの**前提関係**を示す。

* 第1章は全章の基礎となる
* 第2章の語彙定義を用いて第3章の構文構築を行う
* 第3章の構造を前提として第4章で意味役割を定義する
* 第5章は `Topic` `State` `Event` を前提に情報構造を定義する
* 第6章は前章までの内容を受けて未確定領域を整理する

---

## 2. 語彙項目と構造体の依存関係

```mermaid
flowchart TD
    subgraph Lexical["語彙項目"]
        Noun["noun"]
        Verb["verb"]
        Adverb["adverb"]
        CaseNode["case"]
        Marker["marker"]
    end

    subgraph Struct["構造体"]
        Entity["Entity"]
        Constraint["Constraint"]
        Action["Action"]
        Modifier["Modifier"]
        Argument["Argument"]
        Auxiliary["Auxiliary"]
        State["State"]
        Event["Event"]
        Topic["Topic"]
        Sentence["Sentence"]
        NominalizedEvent["NominalizedEvent"]
    end

    Noun --> Entity
    Verb --> Action
    Adverb --> Modifier
    Modifier --> Action

    Entity --> Argument
    CaseNode --> Argument

    Action --> State
    Argument --> State
    Auxiliary --> State

    Action --> Event
    Argument --> Event
    Auxiliary --> Event

    State --> Constraint
    Constraint --> Entity

    Entity --> Topic
    Marker --> Topic

    Topic --> Sentence
    State --> Sentence

    Event --> NominalizedEvent
    Marker --> NominalizedEvent
    NominalizedEvent --> Argument
```

本図は、構文層で確定している**構築関係**をまとめたものである。

特に中心となる流れは次の通りである。

```text
noun → Entity
verb → Action
Entity + case → Argument
Action + Arguments → State / Event
Entity + marker → Topic
Topic + State → Sentence
Event + marker → NominalizedEvent
```

---

## 3. 意味概念の依存関係

```mermaid
flowchart TD
    Topic["Topic"] --> About["about(topic.entity, state)"]
    State["State"] --> About

    State --> Focus["Focus(State)"]
    State --> Modality["Modality(State)"]
    State --> TenseState["Tense(State)"]
    State --> AspectState["Aspect(State)"]

    Event["Event"] --> TenseEvent["Tense(Event)"]
    Event --> AspectEvent["Aspect(Event)"]
```

本図は、意味層および情報構造で確定している**作用関係**を示す。

ここで重要なのは次の点である。

* `Sentence` の意味は `about(topic.entity, state)` として理解される
* `Focus` は `State` に作用する
* `Tense` と `Aspect` は `State` または `Event` に作用しうる
* `Modality` は現時点では `State` に作用するものとして定義されている

---

## 4. 依存関係図から見える現在の骨格

現在の文法の骨格は、依存関係として見ると次のように整理できる。

```text
語彙
├ noun → Entity
│   ├ Entity + case → Argument
│   └ Entity + marker → Topic
├ verb → Action
│   └ Action + Arguments → State / Event
├ adverb → Modifier → Action
├ State → Constraint → Entity
├ Event + marker → NominalizedEvent → Argument
└ Topic + State → Sentence

Sentence
↓
意味・情報構造
```

この骨格では、`Constraint` と `NominalizedEvent` が
既存の構造へ再接続する点が重要である。

---

## 5. 図に含めていない未確定の接点

次の事項は現時点では未確定であるため、本図には組み込んでいない。

* `Role` の体系
* `Role` と `case` の対応
* `case` と `marker` の関係
* `Auxiliary` の語彙体系
* `Auxiliary` の具体的な構文位置
* `State` と `Event` の構文的な区別方法
* `Constraint` の結合規則とスコープ
* `Modifier` の適用順序とスコープ
* Topic marker の体系
* 名詞化 marker の体系
* 従属節
* 文連結
* 疑問文
* 比較構文

---

## 6. 本資料で確定していること

本資料で図示した内容のうち、確定している事項は次の通りである。

* 文法の中心構造は `Sentence = Topic + State`
* `Topic` は文の説明対象である
* `State` は説明構造である
* `Event` は出来事である
* `State` と `Event` は同じ Struct 形を持つ
* `Constraint` は `State` を用いて `Entity` を限定する
* `NominalizedEvent` は `Argument` の値として使用できる
