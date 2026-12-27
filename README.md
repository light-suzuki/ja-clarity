# ja-clarity

AIに、人がふつうに書くような自然な日本語で答えさせるための共通指示とスキルです。チャットの返事から報告、解説、コードのコメントまで、ふだんの出力すべてに使います。

「仕事ができる人って、返信が早い人のことなんじゃないかと最近思う。」と話しかけたとき、`gpt-5.6-sol` はこう答え始めました。

> かなり本質を突いていると思います。

この指示を入れると、同じモデルの返事がこう始まりました。

> 返信が早い人は、相手の仕事を止めないんですよね。すぐ答えられなくても「確認して明日返します」と早めに伝えるだけで、かなり仕事が進みやすくなります。

「それ、本質です」「半分は合っています」のように相手の話を判定する言い方、「継続とは、何度止まっても再開すること」のような決め台詞、「言葉が刺さる」のような言い回し、「結論から言うと」で始めて箇条書きで答え、次の話題に誘うお決まりの流れをやめ、ふつうの日本語に戻します。考え方は[スキル本体](skills/ja-clarity/SKILL.md)に、AIの返事と直した文は[直し方の例](skills/ja-clarity/references/habits.md)にまとめました。AI生成率の判定機能はありません。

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

- [どんな文章がAIらしく読まれているか](skills/ja-clarity/references/evidence.md)に、報道、SNSの声、集計、研究をまとめました。
- [自然な日本語とは何か](skills/ja-clarity/references/sources.md)に、文化審議会の報告や言葉の研究と、そこから取り入れたことを書きました。
- [指示の有無での比較](docs/evaluation.md)と、その[回答の原文](docs/evaluation-outputs.md)を載せました。[検証用の質問](examples/prompts.txt)はすべて架空です。

## 利用条件

独自に作成した指示文と作例は [MIT License](LICENSE) で公開しています。再配布時には著作権表示と許諾文を残してください。[出典と利用条件](skills/ja-clarity/NOTICE.md)も併せてご覧ください。リンク先の資料にはそれぞれの利用条件が適用されます。

このパッケージはテキストだけで動き、原稿を外部へ送信するプログラムは含みません。AIサービスに入力する文章の取り扱いは、利用先の設定や規約によって変わります。
