# ja-clarity

AIに、人が書いたふつうの日本語として読める文章を書かせるための共通指示とスキルです。解説、報告、返事、文書、コードのコメントまで、ふだんの出力すべてに使います。目標は、新聞の記事やNHKのニュース、教科書のような、書き手の姿が見えない文章です。

AIの文章には、題材が変わっても同じ書き手の癖が表れます。例えば、灯台の説明はこうなりがちです。

> 灯台は、単なる光を放つ建物ではなく、海上交通の安全を支える重要な施設である。その大きな特徴は、光の色や点滅の間隔によって個々の灯台を識別できる点にある。

このスキルでは、灯台で実際に起きていることを文にするよう指示しています。

> 灯台は、夜の海で船が自分の位置を確かめるための施設である。光の色と点滅の間隔は灯台ごとに決まっていて、海図に載っている。船員はそれを見比べ、どの灯台の光かを見分ける。

どちらも、指示に載せるために作った例です。箇条書きや見出し、太字、長さ、構成は、内容に合わせて自由に使えます。使ってはいけない言葉の一覧もありません。書き方は[スキル本体](skills/ja-clarity/SKILL.md)に、AIが書いた文章どうしの読み比べは[文章を読み比べる](skills/ja-clarity/references/habits.md)にあります。AIが書いたかどうかを判定する機能はありません。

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
- [読み比べの記録](docs/evaluation.md)と[回答の原文](docs/evaluation-outputs.md)を載せました。OpenAIの5モデルに、合わせて12種類の文章を頼んだ比較では、通して自然に読めた文章が、指示なしの36本中18本から、指示ありの36本中32本に増えました。小さいモデルでは効果が小さく、もともと自然に書けるモデルでは差が見えません。依頼の文面は[こちら](examples/prompts.txt)です。

## 利用条件

独自に作成した指示文と作例は [MIT License](LICENSE) で公開しています。再配布時には著作権表示と許諾文を残してください。[出典と利用条件](skills/ja-clarity/NOTICE.md)も併せてご覧ください。リンク先の資料にはそれぞれの利用条件が適用されます。

このパッケージはテキストだけで動き、原稿を外部へ送信するプログラムは含みません。AIサービスに入力する文章の取り扱いは、利用先の設定や規約によって変わります。
