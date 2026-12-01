# Codex への引き継ぎ（2026-12-01 時点）

この文書は公開リポジトリに含まれる。非公開の情報を追記しない。

## A. 別の PC での準備（依頼者が画面操作で行う）

1. Git（Git for Windows）、Node.js（v24 系）、GitHub Desktop、Codex をインストールする。
   表示確認をローカルで行う場合は Python も入れる。
2. GitHub Desktop で push 権限のあるアカウントにサインインし、
   File → Clone repository から `tategaki-site` をクローンする。
3. Codex でクローンした `tategaki-site` フォルダを開く。
   信頼の確認が出たら、フォルダが正しいことを見てから許可する。
4. 下の「B」をコピーし、最初のメッセージとして送る。

ふだんの使い方: 作業前に GitHub Desktop で Fetch origin → Pull origin を押す。
作業後は未 push の変更が残っていないか見る。2台で同時に編集しない。

Pro フォーマットを変更するときだけ、`tategaki-addon` も同じ親フォルダにクローンする。

## B. 最初に渡すプロンプト

```text
このリポジトリは、Googleドキュメント用の縦書きアドオン「TateGaki」の公式サイト
（https://tategaki.site/）です。これまで Claude Code で運用してきました。
完全移行ではなく、今後は Codex と Claude Code のどちらからでも修正し、
どちらの更新も GitHub の main に集約します。

【必ず守ること】
- 最初に AGENTS.md を読み、次に README.md を読んでください。
- リポジトリは public で、main への push が本番公開になります。
- 私はターミナルを使いません。コマンドはあなたが実行し、結果は日本語で、
  ブラウザで確認できる形で報告してください。
- 差分を報告し、commit / push の前に私の承認を得てください。

【現在の状況（2026-12-01 時点）】
- 公開サイトは commit 72c8a58 の内容と一致していました（その後、Codex 用の
  文書を追加）。最新の状態は git で確認してください。
- 公表中の実績の基準日は 2026-11-17。正本は data/stats.json です。
- 進行中のコード変更、オープンな Issue / PR は見つかっていません。

【未解決の課題】
- terms.html の「カスタムレイアウト」は、規約改定のときに見直す予定です。
  依頼があるまで変更しないでください。
- トップページの title は 2026-09-20 に元へ戻し、様子見としました。
  再計測の結果は記録が見つかっていません。依頼なしに変更しないでください。

【次にやるべきこと】
決まった作業はありません。次の確認を終えたら、私の依頼を待ってください。

【最初に確認してほしいこと（今回は変更・commit・push をしない）】
1. 読み込んでいる指示ファイルと、AGENTS.md の要点を5行で説明する。
2. git status が空か。git fetch 後、HEAD と origin/main が一致するか。
   ネットワークなどの許可が必要なら、私に求める。
3. git --version、node --version が動くか。git の user.name / user.email が
   設定されているか（値は表示せず、有無だけ報告する）。
4. node scripts/build-stats.mjs を2回実行し、両方が正常終了するか、
   「0 マーカー未検出」と表示されるか、ページ一覧のチェックが一致するか。
   アドオンが隣に無ければ、Pro の照合スキップは正常です。
5. git diff に内容の変更がないか。改行だけの差が出たら、破棄せず報告する。
6. 日本語ファイル名の画像が images/ に5枚あるか。
7. この環境での制限（push、ネットワーク、フォルダ外の読み取り、ブラウザ確認）を
   分かる範囲で報告する。push は試さない。

結果を「問題なし／要対応／未確認」に分けて報告してください。
```

## C. MCP サーバー

このリポジトリ専用の MCP サーバーはなく、サイトの修正に MCP は不要。
必要になったときの `~/.codex/config.toml` の案（**書式は要確認**。値は書かない）:

```toml
[mcp_servers.example]
url = "https://example.com/mcp"
bearer_token_env_var = "EXAMPLE_MCP_TOKEN"
```

## D. 要確認（Codex 側の仕様）

- CLI・IDE 拡張・デスクトップアプリで、`AGENTS.md` の読み込みと設定が同じか。
- 信頼設定、サンドボックス、承認で、push・ネットワーク・フォルダ外の読み取りが
  どこまで許可されるか。
- GitHub Desktop の認証情報を、Codex が実行する `git push` から使えるか。
  使えない場合は、承認後に GitHub Desktop の Push origin を押す。
- GitHub Desktop 同梱の Git は、Codex から使えないことがある（そのため別途 Git を入れる）。
