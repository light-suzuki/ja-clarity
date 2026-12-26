# ja-clarity

ふだんのチャットから、作業報告、解説、原稿、画面の短い文言まで、AIが自然な日本語を書くための共通指示とスキルです。

「火曜に届くんですよね」と聞かれたら、どちらの返事が読みやすいでしょうか。

> その認識は半分合っています。ここで重要なのは、発送日と到着日の違いです。

> 火曜は発送日です。届くのは水曜の予定です。

聞かれたのは荷物が届く日です。日付の行き違いを説明すれば、相手の理解度を採点する必要はありません。逆に、友人が「上履きを忘れた」と困っているなら、「大丈夫、受付で借りられるよ」の「大丈夫」には役割があります。

こうした場面ごとの書き分けを、[スキル本体](skills/ja-clarity/SKILL.md)と[読み比べの例](skills/ja-clarity/references/review.md)にまとめました。禁止語の一覧やAI生成率の判定機能はありません。

## 使い方

**普段の返事にも反映させるには、[共通指示](docs/always-on.md)を `AGENTS.md` に追記してください。** これだけでも使えます。スキルは必要なときに例を詳しく読むためのものです。

このリポジトリをダウンロードし、`skills/ja-clarity` を下表の場所にフォルダーごとコピーします。すでに同名のスキルがある場合は内容を比較してから更新してください。既存の `AGENTS.md` はほかの設定を残します。

| 利用先 | 共通指示の追記先 | コピー後のスキル本体 |
|---|---|---|
| [Codex](https://developers.openai.com/codex/guides/agents-md/) | `~/.codex/AGENTS.md` | [`~/.agents/skills/ja-clarity/SKILL.md`](https://developers.openai.com/codex/skills/) |
| [OpenCode](https://opencode.ai/docs/instructions/) | `~/.config/opencode/AGENTS.md` | [`~/.config/opencode/skills/ja-clarity/SKILL.md`](https://opencode.ai/docs/skills/) |

`~` は利用者のホームディレクトリです。両方を同じ環境で使う場合、OpenCode も `~/.agents/skills` を探すので、スキルはそこに一つ置けば共用できます。特定のプロジェクトだけで使うときは、プロジェクトの `AGENTS.md` と `.agents/skills/ja-clarity/` を使います。

新しいセッションを開き、いつもどおりに質問します。読み込み自体を確認したいときは「ja-clarity を使って、この案内を推敲してください」と、対象の文を添えて依頼できます。

## 資料と検証

- [自然な日本語とやさしい日本語](skills/ja-clarity/references/usage.md)では、上履きの案内を読む人に合わせて四通りに書き分けました。
- [日本語の省略](skills/ja-clarity/references/japanese.md)と[場面別の例](skills/ja-clarity/references/contrasts.md)では、何を省くと読み手が迷うかを考えます。
- [行政・放送・出版・新聞の資料](skills/ja-clarity/references/sources.md)と[SNSの声・研究・既存のOSS](skills/ja-clarity/references/evidence.md)に、参考にした資料と編集上の判断を記しました。
- [OpenCodeでの比較](docs/evaluation.md)には、設定なしのほうが自然だった例も掲載しています。[検証用の質問](examples/prompts.txt)はすべて架空です。

## 利用条件

独自に作成した指示文と作例は [MIT License](LICENSE) で公開しています。再配布時には著作権表示と許諾文を残してください。[出典と利用条件](skills/ja-clarity/NOTICE.md)も併せてご覧ください。リンク先の資料にはそれぞれの利用条件が適用されます。

このパッケージはテキストだけで動き、原稿を外部へ送信するプログラムは含みません。AIサービスに入力する文章の取り扱いは、利用先の設定や規約によって変わります。
