# Grammar Philosophy

## 1. 文は「何かについて何かを言う」

文の基本構造は次である。

```
Sentence = Topic + State
```

これは

```
about(Topic, State)
```

という意味構造に対応する。

つまり文とは

> ある対象について、ある状態を述べるもの

である。

---

## 2. Topicは意味構造では常に存在する

Topicは

* 意味構造では必ず存在する
* しかし表層では省略されることがある

省略されたTopicは

* 文脈
* 前文
* 環境

から推定される。

したがって

```
Sentence = (Topic) + State
```

と考える。

---

## 3. StateとEventは別概念

StateとEventは

* 構造は同一
* 意味役割が異なる

```
State = 説明構造
Event = 出来事
```

Stateは

> 状態や動作の説明

Eventは

> 実際の出来事

を表す。

---

## 4. FocusはStateにかかる

Focusは

```
Focus(State)
```

として扱う。

つまり

* Topicにはかからない
* 文の述べている内容側にかかる

---

## 5. 意味概念を先に定義する

この文法では

* Tense
* Aspect
* Focus
* Modality

などの概念を **意味概念として先に定義する。**

それらを表す手段

* auxiliary
* marker
* case
* 語順

は **実装手段**にすぎない。

つまり

```
意味
↓
統語
```

の順序で考える。

---

## 6. EntityとEntitySetは理論上区別される

理論上は

```
Entity
EntitySet
```

を区別する。

名詞は本来

```
flower = EntitySet
```

のように集合を表す。

Constraintは

```
Constraint(EntitySet) → EntitySet
```

として働く。

ただし文法書では

* 複雑さを避けるため
* 実装を単純にするため

EntityとEntitySetは統合して扱う。
