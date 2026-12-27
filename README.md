# ja-clarity

AIの出力から、いわゆるAI臭さ（AIスロップ）を抜き、伝わる日本語にするための共通指示とスキルです。チャットの返事から作業報告、解説、コードのコメントまで、ふだんの出力すべてを対象にします。

「火曜に届くんですよね」と聞かれたAIが、こう答えることがあります。

> その認識は半分合っています。ここで重要なのは、発送日と到着日の違いです。

これで済みます。

> 火曜は発送日です。届くのは水曜の予定です。

抜きたいのは、予告、相手への採点、太字と箇条書きの多用、「要するに」という言い直し、「〜しておくと安心です」という締めなど、何を聞いても同じ形になる癖です。代わりに何を書くかは[スキル本体](skills/ja-clarity/SKILL.md)と[癖ごとの直し方](skills/ja-clarity/references/habits.md)にまとめました。短くすることが目的ではないので、[省くと伝わらなくなる言葉](skills/ja-clarity/references/japanese.md)も扱います。禁止語の一覧やAI生成率の判定機能はありません。

## 使い方

**普段の返事にも反映させるには、[共通指示](docs/always-on.md)を `AGENTS.md`（Claude Code では `CLAUDE.md`）に追記してください。** これだけでも使えます。スキルは例を詳しく読むためのもので、入れておいても毎回読み込まれるわけではありません。

このリポジトリをダウンロードし、`skills/ja-clarity` を下表の場所にフォルダーごとコピーします。すでに同名のスキルがある場合は内容を比較してから更新してください。既存の `AGENTS.md` や `CLAUDE.md` はほかの設定を残します。

| 利用先 | 共通指示の追記先 | コピー後のスキル本体 |
|---|---|---|
| [Codex](https://developers.openai.com/codex/guides/agents-md/) | `~/.codex/AGENTS.md` | [`~/.agents/skills/ja-clarity/SKILL.md`](https://developers.openai.com/codex/skills/) |
| [OpenCode](https://opencode.ai/docs/instructions/) | `~/.config/opencode/AGENTS.md` | [`~/.config/opencode/skills/ja-clarity/SKILL.md`](https://opencode.ai/docs/skills/) |
| [Claude Code](https://code.claude.com/docs/ja/memory) | `~/.claude/CLAUDE.md` | [`~/.claude/skills/ja-clarity/SKILL.md`](https://code.claude.com/docs/ja/skills) |

`~` は利用者のホームディレクトリです。Codex と OpenCode を同じ環境で使う場合、OpenCode も `~/.agents/skills` を探すので、スキルはそこに一つ置けば共用できます。特定のプロジェクトだけで使うときは、プロジェクトの `AGENTS.md` と `.agents/skills/ja-clarity/` を使います。Claude Code では `CLAUDE.md` と `.claude/skills/ja-clarity/` に置きます。

新しいセッションを開き、いつもどおりに質問します。読み込み自体を確認したいときは「ja-clarity を使って、この文を直してください」と、対象の文を添えて依頼できます。

## 資料と検証

- [行政・放送・出版・新聞の資料](skills/ja-clarity/references/sources.md)と[SNSの声・研究・既存のOSS](skills/ja-clarity/references/evidence.md)に、参考にした資料と編集上の判断を記しました。
- [OpenCodeでの比較](docs/evaluation.md)には、設定なしのほうが自然だった例も載せました。[回答の原文](docs/evaluation-outputs.md)も読めます。比較したのは改訂前の指示で、今の指示はまだ試していません。[検証用の質問](examples/prompts.txt)はすべて架空です。

## 利用条件

独自に作成した指示文と作例は [MIT License](LICENSE) で公開しています。再配布時には著作権表示と許諾文を残してください。[出典と利用条件](skills/ja-clarity/NOTICE.md)も併せてご覧ください。リンク先の資料にはそれぞれの利用条件が適用されます。

このパッケージはテキストだけで動き、原稿を外部へ送信するプログラムは含みません。AIサービスに入力する文章の取り扱いは、利用先の設定や規約によって変わります。
