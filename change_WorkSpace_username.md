Welcome to the pub-note wiki!
##### あなた:

AWS WorkSpaces でバンドルを変更したい。移行作業のため、旧バンドルのWorkSpaceと新バンドルのWorkSpaceを数日間共存させたい。移行作業完了後に旧バンドルのWorkSpaceを削除して、新バンドルのWorkSpaceのユーザ名を旧バンドルのWorkSpaceのユーザー名に変更する方法は？

###### ChatGPT:

とても良い質問です。
AWS WorkSpacesでは「バンドル（Bundle）」を直接変更することはできないため、**新しいバンドルで新規 WorkSpace を作成 → データ移行 → 旧 WorkSpace 削除 → ユーザー名再利用** という流れで行うのが一般的です。
以下に手順をわかりやすく整理します。

------

## 🔧 前提

- WorkSpace はバンドル変更できないため、**新しいバンドルで新規作成**が必要。
- WorkSpaces は「ディレクトリ内のユーザー（ユーザー名）」に紐づきます。
- 同一ユーザー名では同時に複数の WorkSpace を持てません。

------

## ✅ 手順概要

### 1️⃣ 新しい WorkSpace を別ユーザー名で作成

1. AWS マネジメントコンソールで **WorkSpaces → WorkSpaces → Launch WorkSpaces** を選択。
1. 対象のディレクトリを選ぶ。
1. 「Users」で既存ユーザー（例：`taro`）とは**異なるユーザー名**を指定（例：`taro-new`）。
1. 新しい WorkSpace を **新バンドル**で作成。

※ こうすることで、旧 WorkSpace（taro）と新 WorkSpace（taro-new）を数日間共存可能。

------

### 2️⃣ データ移行

- ユーザーが必要なファイルや設定を旧 WorkSpace から新 WorkSpace にコピーします。
  - OneDrive や S3、または共有ドライブ経由でコピー。
  - ドメイン参加している場合はローミングプロファイルや FSx なども活用可能。

------

### 3️⃣ 旧 WorkSpace を削除

移行が完了したら：

1. AWS コンソールで旧 WorkSpace（ユーザー `taro`）を選択。
1. 「Actions → Remove WorkSpace」で削除します。
1. 数分～数十分後にディレクトリ上のユーザー `taro` の WorkSpace 紐付けが解除されます。

------

### 4️⃣ 新 WorkSpace のユーザー名を旧ユーザー名に変更

AWS WorkSpaces 自体では「ユーザー名変更」はできませんが、**ディレクトリサービス上でユーザー名を変更**することで対応可能です。

以下、ディレクトリタイプ別の方法です。

------

#### ■ **Simple AD / AD Connector 使用時**

1. ディレクトリサービス（AD 管理ツールなど）で：
   - 新ユーザー (`taro-new`) のアカウント名を `taro` に変更。
   - もしくは、`taro` アカウントを削除して `taro-new` を `taro` にリネーム。
1. WorkSpaces コンソール上で自動的に新しいユーザー名として反映されます。

------

#### ■ **AWS Managed Microsoft AD 使用時**

1. 管理者権限で AD 管理ツール（Active Directory Users and Computers）を開く。
1. 対象ユーザー (`taro-new`) を右クリック → 「Rename」→ `taro` に変更。
1. 「userPrincipalName」や「sAMAccountName」も必要に応じて修正。

この変更後、WorkSpaces 側でも「ユーザー名」が新しく反映されます（WorkSpace はディレクトリユーザーに紐づくため）。

------

### 5️⃣ 確認

- 新しい WorkSpace に `taro` としてログインできることを確認。
- データ・アプリ・設定が想定どおり移行されていることを確認。

------

## 💡ポイント

- 「WorkSpace のユーザー名」は AD 上のユーザーに紐づくため、**AD 側でのユーザー名変更が鍵**。
- 「WorkSpace の再紐付け」操作は不要。ディレクトリ上のユーザー名を変えれば自動的に反映されます。
- データ移行中は、旧 WorkSpace と新 WorkSpace を同時稼働させられます。

------

## 🧭 まとめフロー

| ステップ | 作業内容                                       |
| -------- | ---------------------------------------------- |
| 1        | 新バンドルで別ユーザー名の WorkSpace を作成    |
| 2        | データ移行（S3, OneDrive, 共有ドライブなど）   |
| 3        | 旧 WorkSpace を削除                            |
| 4        | ディレクトリで新ユーザー名を旧ユーザー名に変更 |
| 5        | 新 WorkSpace で旧ユーザー名でのログイン確認    |

------

希望があれば、
💬「使用しているディレクトリタイプ（Simple AD / AD Connector / AWS Managed Microsoft AD）」
を教えていただければ、その環境に合った**具体的なコマンドや管理画面操作**を詳しく書きます。

どのタイプをお使いですか？

##### あなた:

AWS Managed Microsoft ADを使用しています

###### ChatGPT:

了解しました 👍
AWS Managed Microsoft AD（AWS Managed AD）を使っている場合は、**Active Directory ユーザー名のリネームで WorkSpaces のユーザー名を引き継ぐ**のが正式かつ安全な方法です。
以下に、あなたの要件（旧バンドルと新バンドルの共存 → データ移行 → ユーザー名引き継ぎ）に合わせた**具体的手順**を整理しました。

------

## 🧩 前提状況

- ディレクトリタイプ：**AWS Managed Microsoft AD**
- 旧 WorkSpace（旧バンドル）と新 WorkSpace（新バンドル）を一時的に共存させたい
- 最終的に旧ユーザー名（例：`taro`）を新 WorkSpace 側で使いたい

------

## ✅ 手順の全体像

| ステップ | 概要                                                         | 目的                                  |
| -------- | ------------------------------------------------------------ | ------------------------------------- |
| 1️⃣        | 新バンドルで別ユーザー名（例：`taro-new`）の WorkSpace を作成 | 旧 WorkSpace と並行運用               |
| 2️⃣        | データ移行（プロファイル、ファイルなど）                     | 新環境への引き継ぎ                    |
| 3️⃣        | 旧 WorkSpace を削除                                          | ユーザー `taro` の紐付けを解除        |
| 4️⃣        | Active Directory でユーザー `taro-new` を `taro` にリネーム  | 新 WorkSpace に旧ユーザー名を引き継ぐ |
| 5️⃣        | WorkSpaces でユーザー名変更の反映を確認                      | ログイン検証                          |

------

## 🪜 詳細手順

### 1️⃣ 新バンドルで WorkSpace 作成

1. AWS コンソール → **WorkSpaces** → **Launch WorkSpaces** を選択。
1. 対象ディレクトリを選択（AWS Managed Microsoft AD）。
1. ユーザー選択画面で：
   - 旧ユーザー（例：`taro`）は選ばず、
   - 新規にユーザー（例：`taro-new`）を追加。
     ※これは AD に存在しなくても、作成時にディレクトリへ追加されます。
1. **新バンドル**（新しいスペックやOS）を選び、WorkSpace を作成。

➡️ これで、

- `taro`（旧 WorkSpace）
- `taro-new`（新 WorkSpace）
  の2つが共存可能です。

------

### 2️⃣ データ移行

旧 WorkSpace から新 WorkSpace へ、ユーザーデータをコピーします。

**おすすめの方法：**

- **OneDrive / SharePoint / FSx / Amazon WorkDocs**
  → ドメインユーザー間で安全に共有可能。
- **RDP接続で直接ファイルコピー**
  → 同一VPC内なら有効（セキュリティグループ要確認）。

------

### 3️⃣ 旧 WorkSpace を削除

移行が完了したら：

1. AWS コンソール → **WorkSpaces** → 対象ユーザー `taro` の WorkSpace を選択。
1. **Actions → Remove WorkSpace** を実行。
1. 完全削除まで数分〜数十分待ちます。
   ※この時点で、ADユーザー `taro` はまだ存在していますが、WorkSpace との紐付けは解除されます。

------

### 4️⃣ ユーザー名のリネーム（AD管理ツールで実施）

#### 🔹 方法A：既存ユーザーをリネームする

1. AWS Managed Microsoft AD 管理者用の EC2（Windows 管理用インスタンス）にログイン。
1. **Active Directory Users and Computers (ADUC)** を開く。
1. `taro-new` ユーザーを右クリック → **Rename**。
   - 表示名を `taro` に変更。
1. プロパティを開き：
   - 「Account」タブの **sAMAccountName** を `taro` に変更。
   - 「User logon name（UPN）」も `taro@yourdomain.local` に変更。
1. 保存して閉じる。

#### 🔹 方法B：旧ユーザー削除 → 新ユーザーリネーム

もし旧ユーザー `taro` がまだ AD に残っている場合：

1. `taro` ユーザーを削除（WorkSpace 削除後であれば問題なし）。
1. `taro-new` を上記手順で `taro` にリネーム。

------

### 5️⃣ WorkSpaces 側の反映確認

- 数分後、AWS コンソールの **WorkSpaces → Users** を開くと、ユーザー名が `taro` に更新されているはずです。
- ユーザー `taro` として新 WorkSpace にログインできることを確認します。

------

## ⚠️ 注意点

- AD のユーザー名変更はドメイン全体に影響するため、他のシステム連携（SSOなど）に注意。
- WorkSpace 削除後、AD 内の「旧ユーザー」エントリを残したままだと、リネーム時に重複エラーになります。
- リネームが反映されるまでに数分～最大1時間ほどかかる場合があります。

------

## ✅ まとめ

| フェーズ       | 操作                                    | 実施場所       |
| -------------- | --------------------------------------- | -------------- |
| 準備           | 新バンドルで別ユーザーの WorkSpace 作成 | AWS コンソール |
| 移行           | データ移行                              | WorkSpace 内   |
| クリーンアップ | 旧 WorkSpace 削除                       | AWS コンソール |
| ユーザー名変更 | `taro-new` → `taro` にリネーム          | AD 管理ツール  |
| 確認           | 新 WorkSpace で旧ユーザー名でログイン   | WorkSpaces     |

------

もし希望があれば、
💻「AWS Managed AD 管理用の EC2 で Active Directory Users and Computers を使った具体的な操作手順（画面付き）」
を日本語手順書風に作成できます。

そのような操作マニュアル（例：社内配布用）も作成しますか？

##### あなた:

操作マニュアルの作成もお願いします。

###### ChatGPT:

承知しました ✅
以下は **「AWS Managed Microsoft AD環境で WorkSpace のユーザー名を旧バンドル用ユーザー名に変更するための操作マニュアル」** です。
社内手順書として配布できるように、スクリーンショット挿入位置や注意点も含めて構成しています。

------

# 🧭 AWS WorkSpaces ユーザー名変更手順書

**対象環境:** AWS Managed Microsoft AD
**目的:**
新しいバンドルで作成した WorkSpace のユーザー (`taro-new`) を、旧バンドル WorkSpace のユーザー名 (`taro`) に変更し、業務継続を行う。

------

## 1. 構成イメージ

```
旧 WorkSpace ：ユーザー名 taro（旧バンドル）
新 WorkSpace ：ユーザー名 taro-new（新バンドル）
```

最終的には：

```
新 WorkSpace ：ユーザー名 taro（新バンドル）
```

------

## 2. 前提条件

| 項目               | 内容                                                       |
| ------------------ | ---------------------------------------------------------- |
| ディレクトリタイプ | AWS Managed Microsoft AD                                   |
| 管理ツール         | Active Directory Users and Computers (ADUC)                |
| 権限               | AD 管理者権限があるアカウント                              |
| 注意点             | 同一ユーザー名の重複を避ける（旧ユーザー削除後にリネーム） |

------

## 3. 作業の流れ

| ステップ | 作業内容                                                  | 実施場所                   |
| -------- | --------------------------------------------------------- | -------------------------- |
| ①        | 新バンドルで別ユーザー（例：taro-new）の WorkSpace を作成 | AWS マネジメントコンソール |
| ②        | データ移行（旧→新 WorkSpace）                             | 各 WorkSpace 内            |
| ③        | 旧 WorkSpace を削除                                       | AWS マネジメントコンソール |
| ④        | Active Directory 上でユーザー名をリネーム                 | AD 管理ツール (ADUC)       |
| ⑤        | WorkSpaces に変更が反映されることを確認                   | AWS マネジメントコンソール |

------

## 4. 手順詳細

### ① 新バンドルで WorkSpace 作成

1. AWS コンソール → **WorkSpaces** → **Launch WorkSpaces** を選択。
1. 対象ディレクトリ（AWS Managed Microsoft AD）を選択。
1. 「Users」で既存ユーザー（`taro`）ではなく、**新規ユーザー**（例：`taro-new`）を指定。
   - ※この操作で `taro-new` が AD に自動追加されます。
1. 新しいバンドルを選択して作成。
   📸 *スクリーンショット挿入位置例：「Launch WorkSpaces」画面*

------

### ② データ移行

旧 WorkSpace と新 WorkSpace の両方を利用できる期間中にデータを移行します。

**推奨方法:**

- **OneDrive / SharePoint / FSx / WorkDocs** などの共有ストレージ経由。
- **RDP接続で直接コピー**（同一VPC内かつセキュリティグループ許可済み）。

------

### ③ 旧 WorkSpace の削除

1. AWS コンソール → **WorkSpaces** → 旧ユーザー（例：`taro`）の WorkSpace を選択。
1. 「Actions」→「Remove WorkSpace」をクリック。
1. 状態が「Removing」→「Removed」となるまで待機。

📸 *スクリーンショット挿入位置例：「WorkSpace 削除」画面*

⚠️ **ポイント:**
削除完了後も AD 上に `taro` ユーザーは残るため、次の手順で削除またはリネームが必要です。

------

### ④ AD でユーザー名をリネーム

#### (1) 管理用 EC2 にログイン

- AWS Managed Microsoft AD と同一 VPC 内の **Windows 管理サーバー** に RDP で接続。
- 管理者権限を持つドメインユーザーでログイン。

#### (2) AD 管理ツールを開く

1. **[スタート] → [管理ツール] → [Active Directory Users and Computers]** を開く。
1. 対象の OU（例：`Users`）を選択。

📸 *スクリーンショット挿入位置例：「ADUC」画面のユーザー一覧*

#### (3) 古いユーザーが残っている場合は削除

- `taro` ユーザーが存在する場合は右クリック → **Delete**。

#### (4) 新ユーザーをリネーム

1. `taro-new` を右クリック → **Rename**。
1. 表示名を `taro` に変更。
1. 表示後に「sAMAccountName」および「User logon name (UPN)」も修正。

　例）
　- sAMAccountName → `taro`
　- User logon name → `taro@yourdomain.local`

📸 *スクリーンショット挿入位置例：「ユーザーのプロパティ - アカウントタブ」画面*

#### (5) 保存して閉じる

変更後、AD レプリケーションが完了するまで数分待ちます。

------

### ⑤ WorkSpaces で変更を確認

1. AWS コンソール → **WorkSpaces** → **Users** タブを開く。
1. 新 WorkSpace のユーザー名が `taro` に変わっていることを確認。
1. 実際にユーザー `taro` でログインできることを確認。

📸 *スクリーンショット挿入位置例：「WorkSpaces ユーザー一覧」画面*

------

## 5. 注意事項

| 項目                 | 内容                                                         |
| -------------------- | ------------------------------------------------------------ |
| ユーザー重複         | 旧ユーザー `taro` が残ったままだとリネーム時にエラー（重複） |
| レプリケーション遅延 | AD 変更が WorkSpaces に反映されるまで最大60分かかる場合あり  |
| 他システム影響       | SSOや連携システムでユーザー名依存がある場合は事前確認        |
| ログインテスト       | 新ユーザー名（taro）での WorkSpace ログインを必ず確認        |

------

## 6. トラブルシューティング

| 症状                            | 原因                         | 対応                             |
| ------------------------------- | ---------------------------- | -------------------------------- |
| WorkSpaces に旧ユーザー名が残る | AD 同期未完了                | 30〜60分待機後再確認             |
| ユーザーリネームできない        | 同名ユーザーが存在           | 旧ユーザー削除後に再試行         |
| ログインできない                | キャッシュや認証情報の不整合 | WorkSpace を再起動または再ビルド |

------

## 7. 参考ドキュメント

- AWS公式ドキュメント: Manage users and groups in AWS Managed Microsoft AD
- AWS WorkSpaces 管理ガイド – Delete and recreate WorkSpaces

------

この手順書を **PDF や Word 形式** に変換して社内共有することも可能です。
どちらの形式（📄 PDF / 📝 Word）で出力しますか？







ChatGPT の回答は必ずしも正しいとは限りません。重要な情報は確認するようにしてください。