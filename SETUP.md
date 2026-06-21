# プロフィールREADMEのセットアップ手順

GitHubのプロフィールページにこのREADMEを表示するには、
**自分のユーザー名と完全に同じ名前**のリポジトリを作る必要があります。

## 1. プレースホルダーを置き換える

`README.md` の中の以下を自分の情報に書き換えてください。

| 置き換える文字列 | 内容 |
|---|---|
| `OjimaHayato` | あなたのGitHubユーザー名（例: `octocat`） |
| `YOUR_NAME` | 表示したい名前 |
| `your-email@example.com` | 連絡先（不要なら行ごと削除） |

> 💡 `OjimaHayato` はGitHub StatsやカウンターのURLにも使われています。
> エディタの「すべて置換」機能を使うと確実です。

## 2. リポジトリを作成する

GitHubで **ユーザー名と同じ名前** のリポジトリを新規作成します。
（例: ユーザー名が `octocat` なら、リポジトリ名も `octocat`）

- **Public** にすること（Privateだとプロフィールに表示されません）
- "Add a README file" はチェックしなくてOK

## 3. このフォルダをpushする

このフォルダ（`github-profile`）でターミナルから実行します。
`OjimaHayato` は自分のユーザー名に置き換えてください。

```bash
git init
git add README.md
git commit -m "Add profile README"
git branch -M main
git remote add origin https://github.com/OjimaHayato/OjimaHayato.git
git push -u origin main
```

## 4. 確認する

`https://github.com/OjimaHayato` を開くと、プロフィール上部に
READMEの内容が表示されます。🎉

---

## 使っているサービス（カスタマイズ用メモ）

- **シールドバッジ**: https://shields.io （Tech Stackのバッジ）
- **GitHub Stats カード**: https://github.com/anuraghazra/github-readme-stats
- **プロフィール閲覧数カウンター**: https://github.com/antonkomarev/github-profile-views-counter

テーマを変えたい場合は、Stats カードのURLの `theme=default` を
`dark` / `radical` / `tokyonight` などに変更できます。
