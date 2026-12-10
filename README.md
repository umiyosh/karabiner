# Karabiner-Elements 設定

このリポジトリには、macOS のキーボード動作をカスタマイズするための Karabiner-Elements 設定が含まれています。

## ショートカットキー一覧

<!-- shortcuts-table:start -->
| 説明 | 元のキー | 変更後のキー |
|------|---------|-------------|
| Aqua Voiceのハンズフリー起動 (SecureInput回避、docs/adr/0001) | `shift + 英数 + s` | `マウス第5ボタン` |
| iTerm2でcmd+wを無効化 | `英数 + w` | 無効化 |
| Ctrl+[を押したときに、escキーと英数キーを送信する (ANSI/ISO) | `control + [` | `escape` + `英数` |
| Ctrl+]を押したときに、escキーと英数キーを送信する (JIS) | `control + ]` | `escape` + `英数` |
| 英数キーをCommandキーとして使用 | `英数` | `command` (単独押しで英数) |
| かなキーをOptionキーとして使用 | `かな` | `option` (単独押しでかな) |
| Vi Mode: 左移動 | `かな + h` | `←` |
| Vi Mode: 下移動 | `かな + j` | `↓` |
| Vi Mode: 上移動 | `かな + k` | `↑` |
| Vi Mode: 右移動 | `かな + l` | `→` |
| Vi Mode: 左移動 (Shift) | `かな + shift + h` | `shift + ←` |
| Vi Mode: 下移動 (Shift) | `かな + shift + j` | `shift + ↓` |
| Vi Mode: 上移動 (Shift) | `かな + shift + k` | `shift + ↑` |
| Vi Mode: 右移動 (Shift) | `かな + shift + l` | `shift + →` |
| PageUp | `かな + ;` | `page_up` |
| PageDown | `かな + /` | `page_down` |
| Home | `かな + ,` | `control + a` |
| End | `かな + .` | `control + e` |
| Home (Shift) | `かな + shift + ,` | `shift + control + a` |
| End (Shift) | `かな + shift + .` | `shift + control + e` |
| Shift+セミコロンの挙動は変更なし | `shift + ;` | `shift + ;` |
| Shift+Ctrl+セミコロンをセミコロンに変更 | `shift + control + ;` | `;` |
| セミコロンをEnterに変更 | `;` | `Enter` |
| F2を英数+2に変更 | `英数 + 2` | `F2` |
| F7を英数+7に変更 | `英数 + 7` | `F7` |
| F8を英数+8に変更 | `英数 + 8` | `F8` |
| ¥をAlt+¥に変更 | `¥` | `option + ¥` |
| Alt+¥を¥に変更 | `option + ¥` | `¥` |
| 英数+EでVimで編集 | `英数 + e` | `英数 + a` → `英数 + c` → `~/dotfiles/bin/mgv` |
| Shift+Ctrl+SpaceをSlack MuteとSuperwhisperに変更 | `shift + control + space` | `shift + 英数 + space` + `shift + control + space` |
| Arcを起動または前面化 | `かな + 1` | `/usr/bin/open -a 'Arc.app'` |
| iTermを起動または前面化 | `かな + 2` | `/usr/bin/open -a 'iTerm.app'` |
| アカウントAのOrcaを起動または前面化 | `かな + 3` | `/bin/sh ~/.config/karabiner/scripts/focus-orca a` |
| アカウントBのOrcaを起動または前面化 | `かな + 4` | `/bin/sh ~/.config/karabiner/scripts/focus-orca b` |
| Slackを起動または前面化 | `かな + 5` | `/usr/bin/open -a 'Slack.app'` |
| cmuxを起動または前面化 | `かな + 6` | `/usr/bin/open -a 'cmux.app'` |
| Obsidianを起動または前面化 | `かな + e` | `/usr/bin/open -a 'Obsidian.app'` |
| Caps LockをControlに変更 | `caps_lock` | `control` |
| F3をMission Controlに変更 | `F3` | `Mission Control` |
| F4をLaunchpadに変更 | `F4` | `Launchpad` |
| F5をキーボード輝度ダウンに変更 | `F5` | `illumination_decrement` |
| F6をキーボード輝度アップに変更 | `F6` | `illumination_increment` |
| F9を早送りに変更 | `F9` | `fastforward` |
<!-- shortcuts-table:end -->

## Orca を前面に出すキー（かな + 3、かな + 4）

Orca を 2 つのアカウント（A と B）で使い分けています。2 つの Orca は、同じ `/Applications/Orca.app` を、データの置き場所だけ変えて起動したものです。`open -a 'Orca.app'` ではどちらが前面に出るかを選べないため、`scripts/focus-orca` が起動中のプロセスを見分けて前面に出します。

| 引数 | 前面に出す Orca | データの置き場所（`~/Library/Application Support` の下のフォルダ） |
|------|----------------|------------------|
| `a` | アカウント A | `orca`（Orca の既定）。`focus-orca.local` に `a=名前` を書けば替えられます |
| `b` | アカウント B | `focus-orca.local` の `b=名前` で指定します |

`scripts/focus-orca.local` は Git の管理外のファイルです。フォルダの名前を公開しないために分けています。新しい Mac では、次の形で作ります。

```
b=<アカウント B のデータの置き場所のフォルダ名>
```

見分ける手順は次のとおりです。

1. Orca は起動すると、データの置き場所に `SingletonLock` というリンクを作ります。リンクの指す先は「ホスト名-PID」の形の文字列です。
2. `scripts/focus-orca` は、引数に合うデータの置き場所のリンクから PID を読みます。
3. `ps` でその PID が Orca 本体のものかを確かめてから、前面に出します。異常終了で古いリンクが残り、同じ番号を別のプロセスが使っている場合に備えた確認です。
4. その Orca が動いていなければ、Orca の CLI（`Orca.app/Contents/Resources/bin/orca open`）で起動してから前面に出します。

`SingletonLock` は、Orca の土台である Chromium が二重起動を防ぐために使う内部の仕組みです。Orca の版が上がってこの形が変わると、キーを押しても何も起きなくなります。そのときは `scripts/focus-orca` の PID の読み方を直します。
