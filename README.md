# Walkman

**歩きながら、話しながら、コードが生まれる。**

Walk and talk to crystallize ideas into repositories.

## コンセプト

SONYのWalkmanが「歩きながら音楽を聴く」を民主化したように、
Walkmanは「歩きながら開発する」を民主化する。

```
歩く → Claudeと議論する → アイデアが構造化される → リポジトリが生まれる
```

### なぜ必要か

知的作業の中で一番クリエイティブな部分（構想・設計）は、
机の前ではなく歩いている時に起きる。

しかし今のツールは全てPC前提：
- IDE → 机の前
- ターミナル → 机の前
- GitHub → 机の前

**思考は移動中に起きるのに、実装はPCに縛られている。**

Walkmanはこの断絶を解消する：
- 歩きながらClaudeと議論
- 議論が「結晶化」して設計ドキュメントになる
- そのままGitHubにpush
- 家に帰ったらコードが出来ている

### SEは歩く人になる

```
従来のSE:
  机に座る → 仕様書を書く → コードを書く → テストする

WalkmanのSE:
  歩く → 議論する → 「これで大丈夫か？」を問い続ける
  → 仕様書は会話から自動生成
  → コードはエージェントが書く
  → SEの仕事は「問いを立てること」
```

## 使い方

1. スマホでWalkmanを開く
2. 歩きながらClaudeとチャット
3. アイデアが固まったら「結晶化」ボタンを押す
4. リポジトリ構造・README・設計ドキュメントが自動生成される
5. GitHubトークンを入れてpush
6. 家に帰ったらClaude Codeで実装

## デモ

**https://vegibusit.github.io/walkman/**

## 技術スタック

- React + Vite + Tailwind CSS
- Anthropic API (Claude)
- GitHub API
- PWA（モバイルブラウザで動作、インストール不要）

## ライセンス

MIT
