# Burp Japanese Translator

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) ![Java](https://img.shields.io/badge/Java-17+-orange.svg) ![Release](https://img.shields.io/github/v/release/ana464646/burpsuite_japanese)

**Languages:** 日本語 | [English](README.en.md)

> A Burp Suite extension that shows Scanner Issues in Japanese and exports a Japanese report. Requires JDK 17+ and a Montoya-API Burp Suite.

Burp Suite の **診断結果（Scanner Issue）を日本語で読めるようにする**ための拡張です。

## できること

- **Suiteタブ `日本語（診断結果）`** を追加
  - Site map に存在する Issue を一覧表示
  - Issue を選択すると **原文と日本語訳が自動表示**（翻訳は少し遅延して実行）
- Issue 一覧のヘッダ
  - 重大度・確信度などでソート可能
  - `名称(EN)` / `名称(JP)` を並べて表示（`名称(JP)` は自動で翻訳）
- Issue 一覧で Issue を選択して右クリック
  - **`選択Issueを日本語表示`**（ダイアログ表示）
 - 「全Issueを日本語レポート化」ボタン
   - Site map 上のすべての Issue を日本語で文章にまとめて表示（コピーしてレポートに貼り付ける用途）

## 必要要件

- **JDK 17 以上**
- Burp Suite（Montoya API 対応版）
- インターネット接続（翻訳に `translate.googleapis.com` を利用）

## ビルド

PowerShell:

```powershell
cd C:\Users\<ユーザー名>\Documents\github\burpsuite_japanese
$env:JAVA_HOME = "C:\Users\<ユーザー名>\Documents\openjdk-25.0.2_windows-x64_bin\jdk-25.0.2"  # 例
.\gradlew.bat shadowJar
```

生成物:

- `build\libs\BurpJapaneseTranslator-1.0-SNAPSHOT.jar`

## Burp への導入

1. Burp Suite → **Extensions**
2. **Add**
3. **Extension type**: `Java`
4. **Extension file** に `build\libs\BurpJapaneseTranslator-1.0-SNAPSHOT.jar` を指定

## 使い方

- `日本語（診断結果）` タブを開く
  - 上部の「更新」で Site map から Issue を再取得
  - 一覧から Issue を選ぶと、下部に原文と日本語訳が出ます
- 右クリックメニュー
  - Issue を選択した状態で右クリック → **選択Issueを日本語表示**

## 翻訳の仕組み

- 各テキスト（名称、詳細、背景、対策など）を **プレーンテキストに整形** したうえで翻訳します。
  - `<p>`, `<b>`, `<br>` などの HTML らしきタグは削除／改行に変換してから使います。
- 翻訳には **Google 翻訳の非公式エンドポイント** を呼び出しています。
  - `https://translate.googleapis.com/translate_a/single?client=gtx&sl=auto&tl=ja&dt=t&q=...`
  - `sl=auto` で元の言語を自動判定、`tl=ja` で日本語に翻訳します。
- Issue 詳細パネル
  - 選択された Issue のテキストをまとめて翻訳し、「日本語」欄に表示します。
- `名称(JP)` 列
  - 一覧を読み込んだタイミングで、各 Issue 名をバックグラウンドで順次翻訳し、日本語名を埋めていきます。
- 翻訳結果は拡張のメモリ上でのみ扱い、ディスクには保存しません（Burp 本体のプロジェクト保存機能とは別です）。

## 注意

- 無料の翻訳エンドポイントを利用しているため、環境によっては **レート制限/ブロック** される場合があります。
- 翻訳品質は機械翻訳のため完全ではありません。重要な判断には原文も併読してください。
