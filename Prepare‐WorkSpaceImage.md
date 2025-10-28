以下は、**「ドメイン参加済みの AWS WorkSpace 上で、ローカルユーザーを自動作成 → ログイン準備 → Image Checker 実行」**までを自動化する PowerShell スクリプトのサンプルです。

------

## 🧩 PowerShell スクリプト例：`Prepare-WorkSpaceImage.ps1`

```powershell
<#
.SYNOPSIS
  AWS WorkSpaces イメージ作成用ローカル環境を自動準備するスクリプト

.DESCRIPTION
  - ドメイン参加済み WorkSpace でも利用可能
  - ローカル管理者ユーザー作成
  - Image Checker 実行と結果確認までを自動化
  - 最後にイメージ作成準備完了メッセージを表示
#>

# ==== 設定パラメータ ====
$UserName = "LocalImageAdmin"              # ローカルユーザー名
$Password = "ChangeMe!2025"                # ← 必ず安全なパスワードに変更してください
$ImageCheckerPath = "C:\Program Files\Amazon\WorkSpacesConfig\Scripts\ImageChecker.ps1"

# ==== 開始 ====
Write-Host "=== AWS WorkSpaces イメージ作成準備スクリプト ===" -ForegroundColor Cyan

# ==== 1. ローカルユーザーの作成 ====
if (Get-LocalUser -Name $UserName -ErrorAction SilentlyContinue) {
    Write-Host "既にローカルユーザー '$UserName' が存在します。" -ForegroundColor Yellow
} else {
    Write-Host "ローカルユーザー '$UserName' を作成中..." -ForegroundColor Green
    $SecurePassword = ConvertTo-SecureString $Password -AsPlainText -Force
    New-LocalUser -Name $UserName -Password $SecurePassword `
        -FullName "AWS WorkSpaces Image Builder User" `
        -Description "Used for WorkSpaces image creation" `
        -PasswordNeverExpires
    Add-LocalGroupMember -Group "Administrators" -Member $UserName
    Write-Host "ローカルユーザー '$UserName' を管理者グループに追加しました。" -ForegroundColor Green
}

# ==== 2. 不要なユーザープロファイルの検出 ====
Write-Host "`n既存のユーザープロファイルを確認中..." -ForegroundColor Cyan
$Profiles = Get-ChildItem "C:\Users" -Directory | Select-Object -ExpandProperty Name
Write-Host "検出されたユーザープロファイル: $($Profiles -join ', ')"

$AllowedProfiles = @("Administrator", "Default", "Public", $UserName)
$ExtraProfiles = $Profiles | Where-Object { $_ -notin $AllowedProfiles }

if ($ExtraProfiles) {
    Write-Host "⚠️ 以下のプロファイルは削除対象です（手動で削除してください）:" -ForegroundColor Yellow
    $ExtraProfiles | ForEach-Object { Write-Host " - $_" }
} else {
    Write-Host "✅ 不要なユーザープロファイルは検出されませんでした。" -ForegroundColor Green
}

# ==== 3. Image Checker の実行 ====
if (Test-Path $ImageCheckerPath) {
    Write-Host "`nImage Checker を実行中..." -ForegroundColor Cyan
    try {
        $result = powershell -ExecutionPolicy Bypass -File $ImageCheckerPath
        Write-Host $result
    } catch {
        Write-Host "Image Checker の実行に失敗しました: $_" -ForegroundColor Red
    }
} else {
    Write-Host "`n⚠️ ImageChecker.ps1 が見つかりません: $ImageCheckerPath" -ForegroundColor Red
    Write-Host "Amazon WorkSpaces Client Tools が正しくインストールされているか確認してください。"
}

# ==== 4. 次の手順案内 ====
Write-Host "`n=== 次の手順 ===" -ForegroundColor Cyan
Write-Host "1. Windows をログオフします。"
Write-Host "2. ログイン画面で以下を入力してログインします:"
Write-Host "     ユーザー名: .\$UserName" -ForegroundColor Green
Write-Host "     パスワード: $Password" -ForegroundColor Green
Write-Host "3. ローカルユーザーでログイン後、再度 Image Checker を実行して 'All checks passed' を確認。"
Write-Host "4. AWS 管理コンソールから対象 WorkSpace を選び → [Actions] → [Create Image] を実行。" -ForegroundColor Cyan

Write-Host "`nスクリプト完了。" -ForegroundColor White
```

------

## 🚀 実行手順

1. 上記をコピーしてメモ帳に貼り付け、
    `Prepare-WorkSpaceImage.ps1` の名前で保存します。
1. 右クリック → 「**PowerShellで管理者として実行**」を選択。
1. スクリプトが完了したら、表示された手順に従って：
   - ローカルユーザー `. \LocalImageAdmin` でログイン
   - Image Checker で “All checks passed” を確認
   - AWS コンソールでイメージ作成実施

------

## ✅ 特徴

- ドメイン参加済み WorkSpace にも対応
- ローカルユーザーの作成・管理者追加を自動化
- 不要プロファイルの残存チェック付き
- ImageChecker 自動実行
- 次の手順を分かりやすくガイド