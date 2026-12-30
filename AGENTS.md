# エージェント向けルール

## GitHub Actions でのビルド禁止（絶対命令・2026-12-31）

- アプリのビルド（iOS / Android / Mac / Windows。署名・IPA・APK・AAB・TestFlight への送信も含む）に GitHub Actions を使わない。この Mac の Xcode / Android SDK で行う。
- `.github/workflows/` にビルド用の設定が残っていても、起動しない（`gh workflow run`、再実行、起動の条件になる push やタグ）。ビルド用のワークフローを新しく作らない。
- この Mac でビルドできないときは、Actions や有料の CI に切り替えずに止まり、理由をユーザーに報告する。
- すでに動いている定期更新（FreeWatch の日次更新、スキマシアターの上映時間）はビルドではないので、止めない。
- ビルド以外で Actions を新しく使うときも、先に消費の見込みと残りの枠を確認し、ユーザーの OK を得る。
