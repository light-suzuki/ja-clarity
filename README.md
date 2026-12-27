# ja-clarity

AIに、読む人と場面に合った自然な日本語で書かせるための共通指示とスキルです。質問への返事、作業の報告、解説、文書、コードのコメントまで、ふだんの出力すべてに使います。目標は、新聞の記事やNHKのニュースのような、書き手の人柄が表に出ない落ち着いた文章です。

例えば、サーバーの記録を見た人が、こう尋ねたとします。

> ディスクがいっぱいで落ちたのは分かったんだけど、ログ消したのに空きが増えてないのはなんで？

停止した原因は、もう相手に伝わっています。この指示を入れた `gpt-5.6-sol` は、分からないと言われたところから答えました。

> 予約アプリのログ書き込みプロセス（PID 812）が、削除済みの `access.log` を開いたままだからです。
>
> `rm` で名前は消えても、プロセスがファイルを閉じるまで38GBの領域は解放されません。アプリを再起動するかPID 812にログを開き直させると、空き容量が戻ります。再発防止には `logrotate` の設定が必要です。

同じ言い回しでも、自然に読める場面と、そうでない場面があります。そのため、使ってはいけない言葉の一覧は設けず、相手が何を知っていて、何を知りたいのかを考えてから書くように指示しています。箇条書きや見出し、太字は、内容に合わせて自由に使えます。考え方は[スキル本体](skills/ja-clarity/SKILL.md)に、場面と一緒に読んだ例は[文脈の中で読む例](skills/ja-clarity/references/habits.md)にあります。AIが書いたかどうかを判定する機能はありません。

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

- [自然な文章とは何か](skills/ja-clarity/references/sources.md)に、日本語と英語の言語学、文章論、新聞と放送の書き方をまとめました。
- [AIらしい文章とは何か](skills/ja-clarity/references/evidence.md)に、日本語、英語、中国語、韓国語、スペイン語などの研究と、読み手の声をまとめました。
- [読み比べの記録](docs/evaluation.md)と[回答の原文](docs/evaluation-outputs.md)を載せました。`gpt-5.6-sol` では自然に読める返事がそろいましたが、`chat-latest` では一般論やまとめ直しが残ります。[検証用の質問](examples/prompts.txt)はすべて架空です。

## 利用条件

独自に作成した指示文と作例は [MIT License](LICENSE) で公開しています。再配布時には著作権表示と許諾文を残してください。[出典と利用条件](skills/ja-clarity/NOTICE.md)も併せてご覧ください。リンク先の資料にはそれぞれの利用条件が適用されます。

このパッケージはテキストだけで動き、原稿を外部へ送信するプログラムは含みません。AIサービスに入力する文章の取り扱いは、利用先の設定や規約によって変わります。
