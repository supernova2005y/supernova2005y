## Hi there I'm supernova2005y 👋

身近な困りごとを見つけて、AIエージェントと一緒に、まず動くものを早く作り、実際に使いながら改善していくといったスタイルで開発をしています。
趣味で電子工作とちょっとしたコラムの執筆をしています

- **AIエージェントと開発する**：Claude Codeを中心に、CLAUDE.mdによるルール設計、自作Skills、MCPを使ったNotion連携、Geminiとの設定共有など、AIエージェントの開発環境そのものも設計しています。アプリケーションへのLLM組み込みにも取り組んでいます。
- **困りごとから作る**：開発のきっかけは、自分や身近な人が感じた「面倒」「人手が必要」という問題です。
- **使いながら改善する**：まず動くものを作り、実際の利用や検証で見つけた問題を設計・実装にフィードバックします。課題の発見、要件整理、設計方針の判断、動作検証を自分で行うことを大切にしています。

## Projects

### 1. [SNS投稿予約・自動投稿ツール](https://github.com/supernova2005y/sns-toukou-automation)

お店からSNS運用の相談を受けたことをきっかけに開発。課題は投稿ボタンを押すことではなく、「投稿を続ける手間」と「担当者がいないと運用が止まること」でした。

- 公式APIを利用したInstagram・Xへの予約投稿
- Gemini / Claudeによる投稿文の下書き生成
- 生成文の文字数やURL保持をプログラムで検証
- dry-runを既定とし、投稿結果を記録。部分失敗時には投稿済みの送信先への再投稿を防止
- pytestによるテストとGitHub ActionsによるCI

### 2. [ライブ遠征プランナー](https://github.com/supernova2005y/ensei-support)（[公開アプリ](https://ensei-support.vercel.app/)）

名古屋から遠征するたびに、交通・宿・寄り道を個別に調べるのが面倒だったことから開発。宿・最終便・寄り道を組み合わせ、予算付きの旅のしおりを作るWebアプリです。

- 終演時刻から、帰りの最終便に間に合うかを判定
- 楽天トラベルAPIによる宿泊施設の空室検索と料金分類
- 実際の遠征で得た気づきをもとに、機能や判定ロジックを改善
- 確認済みの情報と未確認の情報を区別し、不確かな情報を推測で補わない設計
- 複数の条件を比較しながら、自分で納得してプランを選べるUIを実装

### 3. [labslack](https://github.com/supernova2005y/labslack)

研究室の週当番を決めてSlackに通知するPython製Bot。GitHub Actionsなどを利用して定期実行し、手作業での当番連絡を自動化しています。

## Tech Stack

- **AI / Agents**：Claude Code / MCP / Gemini API / Claude API
- **Languages / Frameworks**：Python / TypeScript / JavaScript / React / Next.js
- **APIs**：Slack API / Instagram Graph API / X API / 楽天トラベルAPI
- **Testing / CI**：pytest / GitHub Actions

## Development

AIコーディングツールを積極的に活用しています。一方で、AIに任せる範囲や開発上のルールを設計し、生成された実装をテストや公式ドキュメントに基づいて検証することを重視しています。

AIを使って速く作るだけでなく、実際の課題を解決できるプロダクトにすることを目指しています。
