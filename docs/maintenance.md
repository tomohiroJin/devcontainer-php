# 環境更新・セキュリティ記録

## 2026-11-05 の更新（Issue #4）

| 対象 | 採用版 | 方針 |
| --- | --- | --- |
| PHP | 8.5.12 | 公式サポート中の最新安定系列 8.5。2027 年末まで通常サポート、2029 年末までセキュリティサポート |
| OS | Alpine 3.24 系（検証時の版は監査記録参照） | 公式 `php:8.5-cli-alpine` の digest を固定し、`apk upgrade` で公開済み修正を適用 |
| Composer | 2.11.1 | 公式イメージからバイナリを取得し、digest も固定 |
| Xdebug | 3.5.3 | 公式 HTTPS ソースを SHA-256 で固定。二重ロードを解消、通常はオフ |
| PHPUnit | 13.4.6 | PHP 8.5 対応。XML 設定も 13.4 に移行 |
| PHPStan | 2.3.5 | level 6、ソースとテストを対象。baseline やエラー無視設定は使用しない |
| PHP CS Fixer | 3.95.28 | PSR-12。危険なルールは無効 |
| Trivy | 0.76.2 | 公式リリースのチェックサムを照合して検証 |

Composer 依存は `composer.lock` に固定。OS パッケージはビルド時に更新するため、完全に同一のイメージが毎回生成されるという保証ではありません。
Xdebug 更新時は `XDEBUG_VERSION` と SHA-256 を同時に更新し、公式配信元から取得したソースを検証してください。
GitHub Actions は完全なコミット SHA で固定し、Dependabot で追従します。Trivy CLI の固定値も更新時に見直します。

### 実施した検証

- DevContainer の Dockerfile をビルドし、PHP 8.5.12 / Xdebug 3.5.3 を確認。
- `vendor` とキャッシュを除いた別コピーで `composer install` を実行し、ロックのみからの導入に成功。
- `composer validate --strict` / `composer check-platform-reqs` が成功。
- `composer check` が成功：**46 テスト・59 アサーション**、PHPStan エラー 0、整形差分 0（39 PHP ファイル）。
- 変更は PSR-12 整形、型の注釈、テストの `void` 戻り値に限定し、サンプルの振る舞いとアサーションは維持。
- Dev Containers CLI 0.90.0 で設定読込・起動・`postCreateCommand` を検証し、`vscode`（UID 1000）で `composer check` が成功。
- Intelephense の実際の言語サーバーに補完要求を送り、`App\Sample::add` の候補を確認。
- PHP Debug の実際の DAP アダプターとコンテナ内 Xdebug を接続し、`src/Sample.php` のブレークポイント停止と `$a = 2` の取得を確認。リポジトリの `Debug PHPUnit` 設定を使用。
- `actionlint` 1.7.12 と `git diff --check` が成功。

VS Code の GUI 操作や各 OS の Docker Desktop では未検証です。補完・デバッグは上記のプロトコル経由で確認しています。
Alpine は musl libc を使用するため、追加のネイティブ拡張・外部バイナリは Alpine 対応を確認してください。

### 脆弱性の調査結果

以下および `security-scan.json` は、記載されたイメージ ID と検査時刻に対する点時刻の記録です。`apk upgrade` により Alpine のパッチ版も変わるため、別の CI ビルドで同じ OS パッチ版になるとは限りません。

2026-11-05 23:40 JST に Trivy で最終イメージ（Alpine 3.24.3、53 OS パッケージ）を検査し、**検出 0 件**。
`composer audit --locked` も開発依存を含めて **既知の脆弱性 0 件**。
最新の再検査対象と結果の要約は [security-scan.json](security-scan.json) に記録しています（下記のレビュー対応で更新）。

比較した Debian 13 ベースでは HIGH/CRITICAL が 44 CVE（86 パッケージ別検出）あり、報告時点で修正版が未提供でした。
Alpine 候補には修正可能な HIGH/CRITICAL が 3 パッケージ分ありましたが、`apk upgrade` 後には検出されなくなりました。
検査の閾値を下げたり `ignore-unfixed` で隠したりせず、ベース変更と修正の適用で対応しています。現時点で脆弱性の例外登録はありません。

スキャン結果は実行時点の DB に基づきます。Trivy は本イメージで OS パッケージを検出しており、ソースから組み込んだ PHP / Xdebug バイナリの全 CVE、エディター拡張や未知の脆弱性まで保証するものではありません。
Composer / Xdebug / PHP は公式の保守中リリースを使用し、継続して更新・再監査してください。
CI は週次と push / PR 時に実行し、HIGH/CRITICAL は未修正分も含めて失敗扱いにします。

### VS Code 拡張の確認

公式 Marketplace から以下の公開版を取得し、公開元と設定を確認しました。拡張のインストールは最新 Marketplace 版を使用し、バージョン固定はしていません。

| 拡張 | 確認版 | ライセンス・費用 |
| --- | --- | --- |
| Intelephense（bmewburn） | 1.18.5 | クライアント MIT、言語サーバーは独自ライセンス。基本補完は無料、有料機能は不使用 |
| PHP Debug（xdebug） | 1.40.2 | MIT |
| EditorConfig（EditorConfig） | 0.18.2 | MIT |
| PHP CS Fixer（junstyle） | 0.3.21 | ISC |
| PHPStan（SanderRonde） | 4.0.19 | MIT、PHPStan Pro 不使用 |
| PHPUnit（recca0120） | 3.9.40 | MIT |

整形ツールや解析ツールを拡張任せに自動取得せず、リポジトリの `vendor/bin` を使う設定にしています。
更新時は Marketplace の保守状況・互換性を再確認してください。

## 参照

- [PHP サポート期間](https://www.php.net/supported-versions.php)
- [PHP 公式 Docker イメージ](https://hub.docker.com/_/php)
- [Composer 公式 Docker イメージ](https://hub.docker.com/_/composer)
- [Xdebug 対応 PHP バージョン](https://xdebug.org/docs/compat)
- [Xdebug 公式配信元](https://xdebug.org/download)
- [PHPUnit](https://phpunit.de/)
- [PHPStan](https://phpstan.org/)
- [PHP CS Fixer](https://cs.symfony.com/)
- [Trivy](https://trivy.dev/)


## 2026-11-06 のレビュー対応

- `libstdc++` が最終イメージに存在しないことを再現し、明示的な導入と CI の前提チェックを追加。
- 公式 Alpine 向け VS Code Server **1.145.0**（commit `a717861c07586a53d83b80d742cd3f59b20a6273`）の配布を公式 API の SHA-256 と照合。
- 非 root ユーザーで Server を起動し、`/version` の応答が上記 commit と一致することを確認。推奨 6 拡張の導入と認識、Server の再起動も検証。
- これは Server の起動・拡張導入の検証であり、デスクトップ版 VS Code の **Reopen in Container** の GUI 接続操作は未検証。
- フォルダ名の異なるコピーから Dev Containers CLI で起動し、ワークスペースが `/workspaces/devcontainer-php` になることと全 46 テスト・59 アサーションの成功を確認。
- PHP の絶対パス指定を DevContainer 専用の VS Code 設定に移動。ホスト側では指定しない。
- `push` の CI 対象を `main` に限定し、PR ブランチの二重実行を防止。
- Trivy の期限付き例外手順と、sudo を使用しない追加パッケージの管理方法を README に明記。現在の例外は 0 件。
- 修正後イメージの **54 OS パッケージ**を再スキャンして検出 **0 件**。時刻・イメージ ID・検査時点の OS 版は `security-scan.json` に記録。

## 2026-12-16 の更新（Issue #21）

[devcontainer-typescript](https://github.com/tomohiroJin/devcontainer-typescript) と [devcontainer-python](https://github.com/tomohiroJin/devcontainer-python) で行った Live Share のホスト構成・GitHub CLI・ローカルホスト対応を、このリポジトリに合わせて取り込みました。調査日は 2026-12-16 です。

### 採用版

| 対象 | 採用版 | 方針 |
| --- | --- | --- |
| PHP | 8.5.13 | `php:8.5-cli-alpine` の digest を更新。8.6 は見送り（下記） |
| OS | Alpine 3.25 系（調査時 3.25.1） | 公式イメージの 8.5 系列が Alpine 3.25 に移行済み。`apk upgrade` は従来どおり |
| Composer | 2.11.4 | 公式イメージの digest を固定（Dependabot #17 の 2.11.2 より新しい） |
| Xdebug | 3.5.3（変更なし） | 安定版の最新。PHP 8.5 まで対応 |
| PHPUnit | 13.5.4 | `composer.json` の下限を `^13.5` に更新（Dependabot #20 の 13.5.1 より新しい） |
| PHPStan | 2.4.0 | 下限を `^2.4` に更新（Dependabot #19 と同じ版） |
| PHP CS Fixer | 3.95.33 | Dependabot #18 と同じ版 |
| GitHub CLI | Alpine の `github-cli`（調査時 2.106.0） | 下記「GitHub CLI の導入元」 |
| Trivy | 0.77.0 | 2026-12-01 公開の最新版。公式リリースのチェックサムを確認 |
| GitHub Actions | checkout 7.0.1、trivy-action 0.36.0、devcontainers/ci 0.3、setup-php 2.40.0 | すべてコミット SHA で固定 |

Composer の依存は `composer update --with-all-dependencies` で更新しました。間接依存では Symfony 8.1 → 8.2、`ergebnis/agent-detector` 2 → 3（PHP CS Fixer の指定範囲内）などが更新され、`myclabs/deep-copy` が不要になりました。

### PHP 8.6 の見送り（Dependabot #12）

- PHP 8.6.0 は 2026-11-17 に公開された安定版です（php-src のタグ `php-8.6.0`）。
- Xdebug の安定版 3.5.3 は PHP 8.5 までの対応で（`package.xml` の上限 8.5.99）、PHP 8.6 に対応する 3.6 系は 3.6.0alpha1（2026-09-08）だけです。#12 の CI も Xdebug の `configure` で `Need a PHP version >= 8.0.0 and < 8.6.0 (found 8.6.0)` となり失敗しています。
- PHPUnit 13.5（`php >=8.4.1`）、PHPStan 2.4、PHP CS Fixer 3.95 の Composer 上の制約は 8.6 を拒否しませんが、デバッグ機能を失うため移行しません。
- PHP 8.5 は 2027 年末まで通常サポート、2029 年末までセキュリティサポートです。Xdebug 3.6 の安定版が出た時点で、`composer.json` の `php` 制約・README・VS Code の `intelephense.environment.phpVersion` と合わせて移行します。

### Live Share と Alpine (musl)

このイメージは Alpine Linux（musl）です。Live Share のホストとして動くかを、到達できる一次資料で調べました。learn.microsoft.com と VS Code Marketplace はこの調査環境から取得できなかったため、GitHub 上の公式リポジトリを参照しています。

| 資料 | 内容 |
| --- | --- |
| [VS Code の Remote Development の Linux 前提条件](https://github.com/microsoft/vscode-docs/blob/main/docs/remote/linux.md)（2026-12-15 承認版） | Alpine 3.22 以降は Dev Containers / WSL で対応。動作確認済みの一覧は **Alpine Linux 64-bit x86** だけで、arm64 の記載はない。必要なのは `musl libgcc libstdc++`。拡張のネイティブコードは glibc 依存で動かない場合があるとの注意 |
| [VS Code の Alpine 用ビルド定義](https://github.com/microsoft/vscode/tree/main/build/azure-pipelines/alpine) | VS Code Server は `alpine-x64` と `alpine-arm64` の両方がビルドされている。拡張の配布対象も `alpine-x64` / `alpine-arm64` に分かれる |
| [VS Code の拡張の対象プラットフォーム判定](https://github.com/microsoft/vscode/blob/main/src/vs/platform/extensionManagement/common/extensionManagement.ts)（`isTargetPlatformCompatible`） | プラットフォーム別に配布される拡張は、`alpine-*` 向けの版がないと Alpine には導入されない（`linux-x64` 版は代わりにならない） |
| [Live Share の旧ドキュメント（Linux）](https://github.com/MicrosoftDocs/live-share/blob/ebf8261d2b3f0801e4baea5a36ec339687715e0a/docs/reference/linux.md)（2022-01 版、2023-04 にリポジトリから削除） | .NET の前提ライブラリとして、Alpine では `openssl1.1 icu krb5 zlib` を記載。前提ライブラリの導入スクリプトも `apk` に対応していた（削除時の説明は「Live Share にはもう不要」） |
| [devcontainers/features の common-utils](https://github.com/devcontainers/features/blob/main/src/common-utils/main.sh) と [`base:alpine` イメージ](https://github.com/devcontainers/images/tree/main/src/base-alpine) | Alpine に `libgcc libstdc++ krb5-libs libintl zlib` などの .NET 向けライブラリを入れる。`base:alpine` は amd64 / arm64 で公開 |

判断:

- Live Share のエージェントが必要とするライブラリ（ICU・Kerberos・OpenSSL・zlib・libstdc++）は Alpine のパッケージで揃うため、`icu-libs icu-data-full krb5-libs libssl3 zlib libgcc libstdc++` を明示して導入しました（`libssl1.1` は Alpine 3.19 以降にないため、現行の .NET が使う `libssl3`）。`icu-data-full` は日本語を含むロケールのデータで、約 30MB 増えます。CI がこれらの存在を amd64 / arm64 で確認します。
- **Live Share 拡張に `alpine-x64` / `alpine-arm64` 向けの版があるか（musl 用のエージェントを同梱しているか）は、Marketplace に到達できず確認できていません。** 旧ドキュメントと前提スクリプトは Alpine を対象にしていましたが、現行の拡張での対応は未確認です。
- glibc 互換層 `gcompat` は、glibc 向けの .NET を動かす手段として信頼できないため入れていません。
- 以上から、ベースイメージは Alpine のまま変更していません。Debian 系（`php:8.5-cli-trixie` など）への変更は、Xdebug のビルド手順の見直し、Trivy の基準（2026-11-05 の比較で Debian 13 ベースには修正版のない HIGH/CRITICAL が 44 件）、イメージサイズの増加を伴うため、実機での確認結果を見て別途判断します。

実機で確認する項目（未検証）:

1. amd64 の Docker（Linux / Intel Mac / Windows）と Apple シリコンの Mac で Dev Container を開き、Live Share 拡張が導入されること（拡張機能ビューで「このプラットフォームでは利用できません」と表示されないこと）。
2. **Live Share: Start Collaboration Session** で共有を開始でき、別アカウントのゲストが参加時に承認を求められること。
3. ゲストで PHP ファイルの補完・PHPStan の診断が表示され、`.env` が見えないこと。
4. GitHub Codespaces（x86_64）で 1.〜3. を確認すること。

### GitHub CLI の導入元

| 候補 | 版（2026-12-16） | 検証 | 更新 |
| --- | --- | --- | --- |
| Alpine の `github-cli`（community） | Alpine 3.25: 2.106.0（3.24 では 2.97.0 のまま） | Alpine の署名鍵で apk が検証。amd64 / arm64 とも同じ手順 | ベースイメージの更新と `apk upgrade` で追従。Alpine の安定版の間は版が固定され、修正は再ビルドで入る |
| GitHub の公式リリース（tar.gz） | 2.107.0（2026-12-10） | 公式の `checksums.txt` の SHA-256 をアーキテクチャごとに Dockerfile に固定（静的リンクの Go バイナリで musl でも動く） | Dependabot の対象外。版と 2 つの SHA-256 を手動で更新 |

Trivy は OS パッケージに含まれるファイルを言語パッケージとしては検査しないため、Alpine の `gh` は Alpine のセキュリティ DB（`github-cli` パッケージ単位）で検査され、組み込まれた Go モジュールごとの検査にはなりません。公式の tar.gz なら Go バイナリとして検査されますが、Dependabot で更新されないため修正の取り込みが手動になります。

**2026-12-21 追記**: 下記「[GitHub CLI をソースからビルドする理由](#github-cli-をソースからビルドする理由)」のとおり、公式リリースのソースからのビルドに変更しました。以下は 2026-12-16 時点の判断の記録です。

公式リリースとの差は 1 つの minor 版だけで、署名の検証と更新を Alpine のパッケージ管理に任せられるため、Alpine の `github-cli` を採用しました。devcontainer-typescript で公式の apt リポジトリを使ったのは Debian の `gh` が大きく遅れているためで、Alpine 3.25 にはこの事情がありません。Alpine 3.24 で 2.97.0 に留まったように安定版の間は版が進まないため、Alpine の版が公式から大きく遅れ、必要な機能が使えなくなった場合は、公式リリースの SHA-256 固定に切り替えます。

### Codespaces / Live Share・ローカルホストの構成

| 項目 | 内容と理由 |
| --- | --- |
| Live Share | `ms-vsliveshare.vsliveshare` をコンテナの拡張に追加し、`liveshare.guestApprovalRequired: true` を既定にした。ゲストはホストの言語サービスを使うため、Intelephense / PHPStan / PHPUnit / PHP Debug の拡張がホストのコンテナにあることが前提（従来どおり導入済み）。ゲストによるデバッグ・タスク・コマンド実行の許可は既定（無効）のまま |
| `.vsls.json` | `.gitignore` 対象はツリーから隠すだけ、`.env` / `.env.*` は完全に除外（`.env.example` を除く）。devcontainer-typescript と同じ設定 |
| `hostRequirements` | 2 コア / 4GB。Codespaces の最小マシンタイプで動作することを明示 |
| `customizations.codespaces.openFiles` | Codespace 作成時に README を開く |
| 基本ツール | ベースイメージには curl・busybox の less / vi だけがあり、Git・OpenSSH クライアント・bash の補完・tzdata はなかった。`git openssh-client less bash-completion tzdata github-cli` を追加（git の pager が使うオプションのため busybox ではない less） |
| `/etc/gitconfig` | Alpine の git のシステム設定は `/etc/gitconfig`（CI で `git config --system` を確認）。github.com の SSH の URL を HTTPS に読み替え、日本語ファイル名をそのまま表示。SSH を使う場合の `/etc/devcontainer/gitconfig-ssh` も用意 |
| github.com のホスト鍵 | `/etc/ssh/ssh_known_hosts`。指紋 3 件を CI が公式の値と照合 |
| シェルの履歴とエイリアス | 名前付きボリューム `/commandhistory`。Alpine の bash は対話シェルで `/etc/bash/*.sh` を読むため、`/etc/bash/devcontainer.sh` に置いた（UID の変更やユーザーに依存しない） |
| タイムゾーン | `containerEnv.TZ` にホストの `TZ`、なければ `Asia/Tokyo`。musl はタイムゾーンのデータを `/usr/share/zoneinfo` から読むため tzdata を追加。PHP の `date.timezone` は変えていない |
| `.gitattributes` | `* text=auto eol=lf`。`.bat` / `.cmd` だけ CRLF。Windows でチェックアウトできないファイル名（末尾の空白・ドット、予約名、大文字小文字だけが違う名前など）はないことを確認 |
| CI | コンテナのジョブを amd64（`ubuntu-latest`）と arm64（`ubuntu-24.04-arm`）の matrix にし、どちらも Xdebug のビルド・全チェック・Composer の監査・Trivy を実行。さらに devcontainers/ci で `devcontainer.json` から起動し、UID の更新・履歴ボリューム・`TZ`・`postCreateCommand` を確認。Windows / macOS では LF でのチェックアウトと、setup-php の PHP 8.5 での `composer check` を実行 |

devcontainer-python の `make doctor`、コミット前フック、検査スクリプト一式は取り込んでいません。

### 検証状況

| 検証 | 結果 |
| --- | --- |
| Composer の更新 | PHP 8.5.13（`php:8.5-cli-alpine` の新しい digest）のコンテナで `composer update` を実行し、ロックを更新 |
| テスト・解析・整形・監査 | 調査環境の PHP 8.5.13（公式イメージ、Xdebug なし）で `composer validate --strict`・`check-platform-reqs --lock`・`composer check`（**46 テスト・59 アサーション**、PHPStan エラー 0、整形差分 0／39 ファイル）・`composer audit --locked`（0 件）が成功。PR の CI でも amd64 / arm64 のコンテナと Windows / macOS のホストで同じ結果 |
| GitHub CLI の公式配布物 | 2.107.0 の amd64 / arm64 の tar.gz を取得し、公式の `checksums.txt` と一致すること、静的リンクであることを確認（比較のため。採用はしていない） |
| github.com のホスト鍵 | 3 件の指紋を公式の値と照合 |
| CI 構文 | チェックサム検証済みの actionlint 1.7.12 で成功 |
| イメージのビルド | 調査環境から Alpine のパッケージミラーに到達できないため、ローカルではビルドできない。PR の CI で amd64 / arm64 ともビルド（Xdebug を含む）に成功し、Alpine 3.25.1、git 2.56.1、gh 2.106.0、OpenSSH 10.6p2、less 710、Live Share の前提ライブラリ、`/etc/gitconfig`、ホスト鍵の指紋、`TZ` を確認 |
| Trivy | PR の CI（Trivy 0.77.0、HIGH/CRITICAL、未修正も対象）で amd64 / arm64 とも検出 0 件。例外は 0 件のまま |
| Dev Container の起動 | PR の CI で devcontainers/ci により `devcontainer.json` から起動し、`vscode` ユーザーの UID 更新、`TZ`（JST）、履歴ボリュームと `HISTFILE`、`postCreateCommand`、`composer check` を amd64 / arm64 で確認 |
| Windows / macOS | PR の CI（windows-latest / macos-latest）で LF でのチェックアウトと、setup-php の PHP 8.5 での `composer check` を確認 |
| 実機 | Docker Desktop（macOS / Windows）上での起動、Codespaces の作成、Live Share のセッションは未検証。上の「実機で確認する項目」を参照 |

## 2026-12-21 の更新（GitHub CLI のソースビルド）

関連: Issue #21

### GitHub CLI をソースからビルドする理由

- main の CI（2026-12-21）で、イメージの `gh` は Alpine 3.25 の `github-cli` の **2.106.0** でした。
- gh 2.107.0 以前は `golang.org/x/net` **v0.63.0** でビルドされており、v0.64.0 で修正された HIGH 2件（CVE-2026-97044、CVE-2026-97047）を含みます。
- gh **2.108.0**（2026-12-16 リリース）は `go.mod` で x/net v0.64.0 を指定しています（タグ `v2.108.0` の `go.mod` で確認）。そのため依存を変更せず、そのままビルドすれば修正版が入ります。
- Alpine の安定版の `github-cli` は 2.106.0 のままで、修正版を待つ手段がありません。
- 2026-12-16 の記録では Trivy の検出を 0 件としていましたが、これは Trivy が OS パッケージ内の Go バイナリを Go モジュールとしては検査しないためで、脆弱な x/net がなかったわけではありません。`/usr/local/bin/gh` に置いたバイナリは apk の管理外なので、Trivy が Go バイナリとして組み込みモジュールごとに検査します（HIGH / CRITICAL は従来どおり CI を失敗させます）。

| 候補 | 版（2026-12-21） | x/net | 検証 | 更新 |
| --- | --- | --- | --- | --- |
| Alpine の `github-cli`（community） | 2.106.0 | v0.63.0（HIGH 2件） | Alpine の署名鍵で apk が検証 | ベースイメージの更新と `apk upgrade`。安定版の間は版が進まない |
| GitHub の公式リリース（tar.gz） | 2.108.0 | v0.64.0（同じ `go.mod` からビルド） | 公式の `checksums.txt` の SHA-256 をアーキテクチャごとに固定 | Dependabot の対象外。版と 2 つの SHA-256 を手動で更新 |
| **公式リリースのソースからビルド（採用）** | 2.108.0 | v0.64.0（ビルド時に確認） | タグをコミット ID と照合、`go.sum`（Go のチェックサムデータベースで検証）で全モジュールを固定、ビルド後に x/net の版・コミット・無変更を確認 | Dependabot は `golang` イメージの digest だけを更新。`GH_VERSION` / `GH_COMMIT` と CI の期待値は手動で更新 |

修正だけを見れば公式の tar.gz（2.108.0）でも同じ x/net が入ります。ソースビルドを選んだのは、devcontainer-java と同じ方式に揃え、入る依存の版をビルドの中で確認できるためです。代わりに、ビルド時間（Go のビルドがアーキテクチャごとに数分）と、ビルド用の `golang` イメージの取得が増えます。

### Dockerfile の `gh-build` ステージ

- `golang:1.27.5-trixie` を digest で固定（gh 2.108.0 の `go.mod` は `go 1.27.3` / `toolchain go1.27.5`）。
- `ARG GH_VERSION=2.108.0`、`ARG GH_COMMIT=2f28d66fec4786d7e0fe6e549407932b73435b81`。タグ `v2.108.0` は軽量タグで、`git ls-remote` の値と clone 後の `git rev-parse HEAD` が同じコミットを指す。`--depth 1` で clone し、`HEAD` が `GH_COMMIT` と一致しなければ失敗する。
- `CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X github.com/cli/cli/v2/internal/build.Version=$GH_VERSION"` で静的リンクのバイナリを作る（musl の Alpine でも動く。CI の Alpine のコンテナで実行して確認）。
- ビルド後、`git status --porcelain` が空（ソースを変更していない）で、`go version -m` の x/net が `GH_XNET_VERSION`（v0.64.0）、`vcs.revision` が `GH_COMMIT`、`vcs.modified=false`、`CGO_ENABLED=0` であることを確認し、1 つでも違えばビルドを失敗させる。パッチは当てない。
- 最終ステージに `/usr/local/bin/gh` としてコピーし、apk の `github-cli` は外した。Alpine のパッケージが入れていた bash の補完（`github-cli-bash-completion`）は、`gh completion -s bash` で `/usr/share/bash-completion/completions/gh` に生成する。パッケージの依存（`git`）は明示して入れている。man ページ（`-doc`）はもともと入っていない。
- ほかのステージと同じく、BuildKit secret `proxy_ca` があれば git（`GIT_SSL_CAINFO`）と Go（`SSL_CERT_FILE`）の CA として使う。なくても動く（CI は secret なし）。

### CI の確認

amd64 / arm64 の両方で、`gh --version` が `gh version 2.108.0` で始まること、`gh` が `/usr/local/bin/gh` であること、apk の `github-cli` が入っていないこと、bash の補完ファイルがあることを確認します。`devcontainer.json` から起動したコンテナでも版を確認します。

### 手動の保守項目と戻す条件

- Dependabot の docker 更新は `FROM` のイメージ（ここでは `golang` の digest）だけを対象にし、`ARG GH_VERSION` / `GH_COMMIT` は追従できません。gh の新しいリリースは手動で確認し、`GH_VERSION`・`GH_COMMIT`（`git ls-remote https://github.com/cli/cli 'refs/tags/vX.Y.Z' 'refs/tags/vX.Y.Z^{}'` で、注釈付きタグなら `^{}` の値）・CI の期待値（`.github/workflows/ci.yml` の 2 か所）を一緒に更新します。新しい版の `go.mod` の `toolchain` が `golang` イメージより新しい場合はイメージも更新し、x/net の版が変わったら `GH_XNET_VERSION` も更新します。
- **Alpine のパッケージに戻す条件**: Alpine（ベースイメージの系列）の `github-cli` が gh 2.108.0 以上（x/net v0.64.0 以上）になったら、`gh-build` ステージ・`COPY --from=gh-build`・補完の生成を削除し、`apk add` に `github-cli` を戻して、CI の `gh` の確認（パスと版）を更新します。

### 検証状況

| 検証 | 結果 |
| --- | --- |
| gh のビルド手順 | 調査環境で `v2.108.0` を `--depth 1` で clone し、`HEAD` が `2f28d66fec4786d7e0fe6e549407932b73435b81` であることを確認。Go 1.27.5 で同じオプションでビルドし、`gh version 2.108.0`、静的リンク、`go version -m` で x/net v0.64.0・`vcs.modified=false`・`CGO_ENABLED=0` を確認。ステージ内の確認コマンドも同じ結果で成功 |
| イメージのビルド | 調査環境では Docker デーモンを使えないため、ローカルではビルドしていない。PR #23 の CI で amd64 / arm64 ともビルドに成功し、`gh-build` ステージの確認（コミット・無変更・x/net v0.64.0・`CGO_ENABLED=0`）も通過 |
| 同梱ツール・Dev Container の起動 | PR #23 の CI で amd64 / arm64 とも、Alpine のコンテナで `gh version 2.108.0`、`/usr/local/bin/gh`、`github-cli` パッケージなし、bash の補完ファイルを確認。`devcontainer.json` から起動したコンテナでも `gh version 2.108.0` |
| Trivy | PR #23 の CI（Trivy 0.77.0、HIGH/CRITICAL、未修正も対象）で amd64 / arm64 とも、Alpine 3.25.1 の OS パッケージ 0 件、`usr/local/bin/gh`（gobinary）0 件。例外は 0 件のまま |
