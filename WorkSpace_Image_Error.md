

# イメージ作成処理でエラー

##### あなた:

AWS WorkSpaces のイメージ作成処理で、「エラーが発生しました」とのエラーメッセージが表示された。Image Cheker で確認したところ「There is more than one user profile on the SorkSpace.」と表示された。コントロールパネルからユーザープロファイを表示して、イメージ作成対象のWorkSpaceのプロファイル、デフォルトのプロファイル、管理者権限のプロファイル以外のプロファイルを削除しWorkSpace を再起動したが、イメージ作成処理で同じエラーが発生し、Image Checker のチェック結果も同じだった。対策は？

###### ChatGPT:

良い質問です。
AWS WorkSpaces のイメージ作成時に `There is more than one user profile on the WorkSpace.` というエラーが出る場合、**WorkSpace 内に複数のユーザープロファイルフォルダが存在している**ことが原因です。
質問文のように「不要なユーザープロファイルを削除しても同じエラーが出る」ケースは、**残骸やレジストリエントリ**が残っていることが多いです。

------

### ✅ 原因の概要

Image Checker は単に「C:\Users」配下のフォルダ数だけでなく、**レジストリ上のユーザープロファイル情報** (`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`) を確認しています。
そのため、削除したように見えても、レジストリや隠しフォルダにプロファイル情報が残っているとエラーが続きます。

------

### ✅ 対策手順（公式推奨手順に準拠）

#### 1. WorkSpace に管理者としてログイン

#### 2. 以下のフォルダを確認

```
C:\Users
```

以下以外のフォルダがあれば削除してください：

- `Administrator`
- `Default`
- `Public`
- （イメージ作成対象ユーザーのフォルダ — 通常は WorkSpace にログインしているユーザー）

例：

```
C:\Users
 ├─ Administrator
 ├─ Default
 ├─ Public
 ├─ WorkSpaceUser   ← OK
 └─ old_user        ← 削除
```

#### 3. レジストリの確認・削除

1. `regedit` を起動

1. 次のキーへ移動：

   ```
   HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList
   ```

1. サブキー（SIDごとのキー）を1つずつ開き、`ProfileImagePath` の値を確認

1. 削除済みユーザーフォルダに対応するパス（例：`C:\Users\old_user`）が残っていれば、そのキーを削除

> ⚠️ **注意**：誤って現行ユーザーのキーを削除しないように注意
> （`C:\Users\<現在ログイン中のユーザー>` は削除しない）

#### 4. 一時ファイルとキャッシュの削除

```
C:\Users\<User>\AppData\Local\Temp
C:\Windows\Temp
```

をクリーンアップツールまたは手動で削除。

#### 5. 再起動して再度 Image Checker を実行

```
C:\Program Files\Amazon\WorkSpacesConfig\Scripts\ImageChecker.ps1
```

（PowerShellを管理者権限で実行）

#### 6. 結果が “Passed” であれば、再度イメージ作成を実行

------

### ✅ それでも解消しない場合

以下も確認してください：

- **ドメイン参加 WorkSpace** の場合、ドメインユーザーが複数ログインしていると複数プロファイルが作成される。
  → イメージ作成時は「ローカルユーザー」で実施する。
- **一時プロファイル（Temp Profile）** が存在する場合も NG。
  → 再ログインして確認し、Temp 表示がある場合は再作成。

------

### 🔧 参考ドキュメント

- AWS公式: WorkSpaces Image Creation Requirements and Best Practices
- AWSサポートナレッジ: "There is more than one user profile on the WorkSpace" error when creating an image

------

必要であれば、`reg query` コマンドで該当キーを一覧化して確認する簡単スクリプトも提示できます。
ご希望ありますか？

##### あなた:

「ドメイン参加 WorkSpace の場合、ドメインユーザーが複数ログインしていると複数プロファイルが作成される。 → イメージ作成時は「ローカルユーザー」で実施する。」とは具体的にどうやる？

###### ChatGPT:

とても良い質問です。
この点は AWS WorkSpaces のイメージ作成でよくつまずくポイントです。
順を追って説明しますね。

------

## 💡 背景

ドメイン参加済み WorkSpace では、
ドメインユーザー（例：`corp\yamada` や `user@example.com`）でログインすると、
Windows は自動的にドメインユーザー用プロファイル（`C:\Users\yamada` など）を作成します。

イメージ作成時にこの状態で実施すると、過去にログインした他のドメインユーザーのプロファイルも残っており、
Image Checker が「複数のユーザープロファイルがある」と検出して失敗します。

------

## ✅ 対応方法：「ローカルユーザー」でイメージを作成する手順

### ① 管理者権限のローカルユーザーを作成

1. 管理者権限でログイン（ドメインアカウントでも可）

1. PowerShell（管理者として実行）を開く

1. 以下コマンドでローカルユーザーを作成します：

   ```
   net user LocalImageAdmin "任意のパスワード" /add
   net localgroup administrators LocalImageAdmin /add
   ```

   > ※ `"任意のパスワード"` の部分は安全なパスワードに変更してください。

1. 確認（任意）：

   ```
   net user LocalImageAdmin
   ```

------

### ② ローカルユーザーでログイン

1. Windows ログイン画面で
   「Other user（他のユーザー）」を選択

1. 次の形式で入力：

   ```
   .\LocalImageAdmin
   ```

   （ドット＋バックスラッシュがポイント。これは「ローカルアカウント指定」です）

1. パスワードを入力してログイン

------

### ③ ローカルユーザーで環境を準備

- 必要なアプリケーションをインストール・設定
- Image Checker（`C:\Program Files\Amazon\WorkSpacesConfig\Scripts\ImageChecker.ps1`）を実行
- 「All checks passed」になることを確認

------

### ④ WorkSpace のイメージを作成

AWS 管理コンソールの WorkSpaces 画面で、
対象 WorkSpace を選び
「**Actions → Create Image**」を実行。

> このとき、ローカルユーザーでログインした状態の WorkSpace が対象です。

------

### ⚠️ 注意事項

- ドメインユーザーで再ログインして設定すると、再び複数プロファイルが作成されてしまいます。
  → イメージ化は「ローカルユーザーで初回ログイン後、1度きり」に行うのが安全。
- イメージ化後のカスタム WorkSpace をドメインに参加させれば、配布後は通常通りドメインユーザーが利用できます。

------

### 🔧 確認コマンド

ローカルユーザーでログインできているか確認するには：

```
whoami
```

結果が `workspacename\LocalImageAdmin` のように表示されればOKです。
（`domainname\user` ではないことを確認）

------

もし希望があれば、
この手順を **PowerShellスクリプトで自動化**（ユーザー作成＋設定）する簡易版を出せます。
希望しますか？







ChatGPT の回答は必ずしも正しいとは限りません。重要な情報は確認するようにしてください。