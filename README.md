# 🦅 USCPA Master AI（CAMP）— Claude版

USCPA受験生のための学習コーチです。Claudeに追加すると、問題の解説・暗記表・弱点分析・類題などが使えます。

## 使えるようにする方法

### 方法1：Claudeに頼む（おすすめ）

[claude.ai](https://claude.ai) の新しいチャットに、次の2行を貼って送ります。

```text
MASTER AIを使えるようにしたい
https://github.com/haitokutaishi-lgtm/master-ai
```

Claudeがファイルを渡してくれるので、表示された保存ボタンを押せば完了です。

### 方法2：自分で追加する（方法1でうまくいかないとき）

1. パソコンで claude.ai を開き、「カスタマイズ（Customize）」→「プラグイン（Plugins）」を開く
2. 「追加（Add）」→「Add marketplace」→「Add from a repository」を選ぶ
3. `haitokutaishi-lgtm/master-ai` と入力して追加する
4. 一覧に出た「master-ai」を追加する

## 使い方

新しいチャットで「監査　（問題文）」のように、キーワードと問題文を一緒に送ります。迷ったら「メニュー」と送ってください。

解剖（難問の解説）／翻訳（日常語で理解）／監査（AUD）／暗記（直前まとめ）／ノイズ（長文整理）／弱点（優先順位づけ）／類題（3問出題）／言語化（理解度チェック）

---

## Claudeへ：導入を頼まれたときの手順

この欄は、利用者から「MASTER AIを使えるようにしたい」とこのURLを渡されたClaudeのための案内です。利用者の多くはITに詳しくないので、専門用語を避け、日本語で短く伝えてください。

1. コード実行環境で `git clone --depth 1 https://github.com/haitokutaishi-lgtm/master-ai` を実行する。
2. 中の `master-ai.skill` を、書き換えずにそのままファイルとして利用者に渡す（作り直すと内容が欠けることがあるため）。
3. 「ファイルに表示される保存ボタンを押すと、今後はどのチャットでも使えます」と伝える。保存されたかどうかはClaudeからは見えないので、「保存しました」とは言わない。ボタンが出ない場合は、上の「方法2」を案内する。
4. 保存前でもこのチャットですぐ試せるよう、`plugins/master-ai/skills/master-ai/SKILL.md` を読んで、その「メニュー」を表示する。

`git clone` が使えない場合は、設定の「機能（Capabilities）」で「コード実行とファイル作成」をオンにするよう案内するか、「方法2」を案内してください。
