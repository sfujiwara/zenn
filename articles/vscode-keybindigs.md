---
title: "VSCode で程々に Emacs 風キーバインド"
emoji: "📄"
type: "tech"
topics:
  - "vscode"
published: true
---

# はじめに

VSCode の元々のショートカットをなるべく潰さない程度に Emacs ライトユーザーの自分が使いやすいようにキーバインドの設定をいじったのでメモ。

たぶん Emacs を使わない人でも便利に使えるはず。
ただし Control キーを Capslock と入れ替えていない人が真似すると、指がもげて死ぬので注意されたし。

Mac の場合はわざわざ設定しなくても大丈夫なものが大半だが、業務以外では Ubuntu を使っているので。

# カーソルの移動

Emacs のカーソル移動をほぼそのまま再現できるようにしている。

```json
  {
    "key": "ctrl+f",
    "command": "cursorRight",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+b",
    "command": "cursorLeft",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+p",
    "command": "cursorUp",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+n",
   "command": "cursorDown",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+a",
    "command": "cursorHome",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+e",
    "command": "cursorEnd",
    "when": "editorTextFocus"
  },
```

# 削除関連

カーソルの右側の文字を削除するやつ。
`ctrl+d` は最悪なくても死なないが、`ctrl+k` はめちゃくちゃ使うのでないと死ぬ。

VSCode 側で `ctrl+k ctrl+s` みたいな `ctrl+k` 始まりの二段階のショートカットがあるが、自分は別に使っていないので潰してしまって問題なし。

```json
  {
    "key": "ctrl+d",
    "command": "deleteRight",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+k",
    "command": "deleteAllRight",
    "when": "editorTextFocus"
  },
```

# 補完候補の選択

Emacs と同じように `ctrl+p` `ctrl+n` で補完候補の選択をできるようにした。
個人的には必須の設定。
めちゃくちゃ頻繁にやる操作なので、そのためにカーソルキーに手を伸ばしたくない。

```json
  {
    "key": "ctrl+n",
    "command": "selectNextSuggestion",
    "when": "suggestWidgetMultipleSuggestions && suggestWidgetVisible && textInputFocus || suggestWidgetVisible && textInputFocus && !suggestWidgetHasFocusedSuggestion"
  },
  {
    "key": "ctrl+p",
    "command": "selectPrevSuggestion",
    "when": "suggestWidgetMultipleSuggestions && suggestWidgetVisible && textInputFocus || suggestWidgetVisible && textInputFocus && !suggestWidgetHasFocusedSuggestion"
  },
```

# ターミナルへの移動

これは Emacs とは特に関係なし。

ターミナルとエディタの移動はキーボードで完結させたい。
ターミナルからエディタへの移動デフォルトで `ctrl+1` `ctrl+2` などが割り当てられているので、それに合わせて `ctrl+0` でエディタからターミナルへ移動できるようにした。

```json
  {
    "key": "ctrl+0",
    "command": "workbench.action.terminal.focus"
  },
```

ちなみに Exploere への移動はデフォルトで `ctrl+shift+e` というショートカットが用意されている。
こっちに合わせるなら `ctrl+t` や `ctrl+shift+t` でも良いかもしれない。

# 競合するやつ

Mac の場合はデフォルトショートカットが cmd キーを使うことが多いので大丈夫だが、Ubuntu の場合はここまでの設定でいくつかの重要なデフォルトショートカットが潰されてしまう。

## 全選択

`ctrl+a` がカーソル移動に取られているので、全選択のショートカットが潰されてしまった。
仕方がないので `ctrl+shift+a` に割り当てている。
まあ頻繁にやる操作ではないので、それほど困ってはいない。

```json
  {
    "key": "ctrl+shift+a",
    "command": "editor.action.selectAll"
  },
```

## 検索

`ctrl+f` がカーソル移動に取られているので、検索のショートカットも潰されてしまっている。
`ctrl+shift+f` にすると、今度はワークスペース内の検索とぶつかってしまうので困った。
Emacs キーバインドと合わせるなら `ctrl+s` でも良いが、これはこれで保存のショートカットと被ってしまう。

最初は以下の方針でやっていた。

- 検索は `ctrl+h` の置換で代用する
- 一応申し訳程度に `ctrl+shift+s` に割り当てる
  - 押しにくいのであんまり使わない想定

だけど、置換で代用がどうも手に馴染まなくて意外と `ctrl+shift+s` を押しちゃうのと、置換がないターミナル上ではどうすんねん問題に直面して、今は以下のようにしている。

- 保存は自動で実行されるようにする
  - `settings.json` の方で `"files.autoSave": "afterDelay"` とする
- 検索は `ctrl+s`

```json
  {
    "key": "ctrl+s",
    "command": "actions.find",
    "when": "editorFocus || editorIsOpen"
  },
```

# ターミナル用

ターミナル側は元々 Emacs のキーバインドが使えるので、一部奪われているショートカットを解除してやれば良い。

## 検索

`ctrl+f` が検索に奪われているのを解除してやる。
代わりに `ctrl+s` に検索を割り当てる。

```json
  {
    "key": "ctrl+f",
    "command": "-workbench.action.terminal.focusFind"
  },
  {
    "key": "ctrl+s",
    "command": "workbench.action.terminal.focusFind",
    "terminalFindFocused || terminalFocusInAny"
  },
```

## クイックオープン

`ctrl+p` と `ctrl+e` がクイックオープンに奪われているのを解除してやる。

クイックオープンを使いたい時は `ctrl+shift+p` でコマンドパレットを開いて `>` を消すのでも良いんだけど、一応 `ctrl+shift+e` に割り当てておいた。

```json
  {
    "key": "ctrl+p",
    "command": "-workbench.action.quickOpen"
  },
  {
    "key": "ctrl+e",
    "command": "-workbench.action.quickOpen"
  },
  {
    "key": "ctrl+shift+e",
    "command": "workbench.action.quickOpen"
  },
```

## `ctrl+k` の扱い

`settings.json` の方で `"terminal.integrated.allowChords": false` と設定してやれば、`ctrl+k` がターミナルに渡るようになる。

# まとめ

元々の VSCode のショートカットを潰さない程度に Emacs のキーバインドが効くようになって概ね満足。

Mac は cmd キーがあるのでショートカットキーが競合しないの偉いんだよね。
Ubuntu にもほしい。
