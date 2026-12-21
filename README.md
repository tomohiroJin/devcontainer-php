# PHP 開発環境

PHP の基本構文・FizzBuzz・デザインパターンを学ぶための DevContainer です。
PHP 8.5 / Composer 2 / PHPUnit 13 / PHPStan 2 / PHP CS Fixer 3 / Xdebug 3 を使用します。
コンテナには Live Share・GitHub CLI（`gh`）・Git・OpenSSH クライアントも入っており、ひとりがホストになってほかの人がゲストとして参加する共同編集にも使えます。
採用バージョンと検証結果は [環境更新・セキュリティ記録](docs/maintenance.md) を参照してください。

## セットアップ

ホストに Docker と VS Code、Microsoft の [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) をインストールします。

```bash
git clone https://github.com/tomohiroJin/devcontainer-php.git
cd devcontainer-php
code .
```

コマンドパレットから **Dev Containers: Reopen in Container** を実行します。
`vscode` ユーザーで起動し、`.devcontainer/post-create.sh` が PHP の版と Composer ファイルの整合性を確認してから、ロック済みの開発依存を導入します。
同じ初期化スクリプトを CI でも実行します。
起動時の alias 追記や常駐サーバーは不要です。Dockerfile を更新した場合は **Rebuild Container** を実行してください。

ホストの OS による違い:

- **macOS**: Apple シリコンでは arm64、Intel では amd64 のイメージがビルドされます。どちらも CI でビルドと全チェック（Xdebug のビルド、Trivy を含む）を実行しています。
- **Windows**: Docker Desktop の WSL 2 バックエンドを使います。リポジトリは WSL 側（例: `~/src`）にクローンして `code .` で開くか、**Dev Containers: Clone Repository in Container Volume** を使うと、ファイル操作が速くなります。Windows 側（`C:\`）に置いたままでも動作しますが、遅くなります。
- **改行コード**: `.gitattributes` で全ファイルを LF に固定しています（`.bat` / `.cmd` を追加する場合だけ CRLF）。`core.autocrlf` の設定に関係なく、Windows でも LF でチェックアウトされます（CI で確認）。
- **`vendor/`**: コンテナとホストで同じディレクトリを共有します。ホストの PHP で `composer install` した場合も、コンテナでは作成時に `post-create.sh` がロックファイルから導入し直します。

### GitHub Codespaces

GitHub のリポジトリページで **Code → Codespaces → Create codespace** を実行すると、同じ Dockerfile と `devcontainer.json` で環境が作られます（2 コア / 4GB 以上、`hostRequirements`）。作成後に README が開き、`post-create.sh` が依存を導入します。

## Live Share で共同編集する

コンテナには **Live Share**（`ms-vsliveshare.vsliveshare`）を導入しています。誰かひとりがホストになり、ほかの人はゲストとして参加します。ホストは、手元の Dev Container（macOS / Windows / Linux）でも、GitHub Codespaces でも構いません。

ホストの手順:

1. 上の手順で Dev Container（または Codespace）を開き、初期化の完了を待ちます。
2. コマンドパレットから **Live Share: Start Collaboration Session** を実行し、GitHub か Microsoft のアカウントでサインインします。
3. 表示された招待リンクをゲストに共有します。
4. ゲストの参加時にはホストの承認が必要です（`liveshare.guestApprovalRequired: true`）。

ゲスト側に必要なのは Live Share 拡張を入れた VS Code（またはブラウザー）だけで、Docker や PHP は不要です。ゲストの OS も問いません。補完・診断（Intelephense / PHPStan）は、ホストのコンテナの拡張から提供されます。

- `.vsls.json` により、`.env` 系のファイル（`.env.example` を除く）はゲストに公開されません。`.gitignore` の対象（`vendor/` など）はツリーに表示しません。
- ゲストにデバッグやタスクの操作を許可する設定は、既定（無効）のままです。必要なセッションでだけホストが許可してください。ターミナルは読み取り専用で共有されます。
- コミットと push はホストが行います。Git と GitHub への認証はホストのコンテナのものを使います（[Git と GitHub CLI](#git-と-github-cli)）。
- 保存時の整形（PHP CS Fixer）は、ゲストの保存では動かない可能性があります。コミット前にホストが `composer format` または `composer check` を実行してください。

**注意（Alpine / musl）**: このコンテナは Alpine Linux（musl）です。VS Code Server は Alpine に対応していますが、公式の対応表で動作確認済みとされているのは x86_64 だけで、arm64（Apple シリコン）は記載がありません。Live Share は .NET で動くエージェントを使うため、必要なネイティブライブラリ（ICU・Kerberos・OpenSSL・zlib・libstdc++）はイメージに入れ、CI で存在を確認していますが、**Live Share のセッションそのものは実機で未検証**です。共有を開始できない場合は、ホストを GitHub Codespaces（x86_64）に切り替えるか、Issue で報告してください。調査の詳細は [環境更新・セキュリティ記録](docs/maintenance.md#live-share-と-alpine-musl) を参照してください。

## Git と GitHub CLI

コンテナには Git、OpenSSH クライアント、**GitHub CLI（`gh`）**、curl、less、bash の補完が入っています。`gh` 以外は Alpine の署名付きパッケージです。`gh` は公式リリース 2.108.0 のソースを Dockerfile の `gh-build` ステージでビルドし（タグをコミット ID と照合、ソースは無変更）、`/usr/local/bin/gh` に置いています。Alpine の `github-cli`（2.106.0）を含む gh 2.107.0 以前は `golang.org/x/net` v0.63.0 を含み、HIGH 2件があるためで、Alpine のパッケージが gh 2.108.0 以上になったら戻します（[記録](docs/maintenance.md#github-cli-をソースからビルドする理由)）。

- **名前とメールアドレス**: VS Code がホストの `~/.gitconfig` をコンテナにコピーします。ホストで未設定の場合（Windows で設定が WSL と Windows の片側にしかない場合、`~/.config/git/config` や `[include]` に書いている場合を含む）は、コンテナで `git config --global user.name` / `user.email` を設定してください。コンテナを作り直すと消えるので、ホスト側にも設定しておくと確実です。
- **HTTPS の認証**: VS Code がホストの認証情報をコンテナに中継します。うまくいかないときは、コンテナで次を実行すると、Git が `gh` の認証を使います。Codespaces では認証情報が最初から用意されています。

  ```bash
  gh auth login --hostname github.com --git-protocol https --web
  gh auth setup-git
  ```

  トークンはコンテナ内の `~/.config/gh/hosts.yml` に保存され、コンテナを作り直すと消えます。使い終わったら `gh auth logout` で消せます。
- **SSH でクローンした場合**: `/etc/gitconfig` で `git@github.com:` の URL を HTTPS に読み替えます。ホストに SSH エージェントがなくても、上の HTTPS の認証で push できます。`.git/config` の URL は書き換えないので、ホスト側は SSH のままです。`git remote -v` は読み替え後の URL を表示します。
- **コンテナでも SSH を使う場合**: ホストの SSH エージェントに鍵を登録したうえで（Windows は `ssh-agent` サービスを起動、macOS は `ssh-add --apple-use-keychain`、Linux は `eval "$(ssh-agent -s)"`）、`export GIT_CONFIG_SYSTEM=/etc/devcontainer/gitconfig-ssh` を設定します。github.com のホスト鍵は `/etc/ssh/ssh_known_hosts` に登録済みで、初回接続の確認は出ず、別の鍵を出すサーバーは拒否されます。指紋は CI が [GitHub の公式の値](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) と照合します。
- **既定値**: 日本語のファイル名をそのまま表示（`core.quotepath=false`）、`init.defaultBranch=main`、`diff.algorithm=histogram` など。ホストからコピーされた `~/.gitconfig` とリポジトリの設定が優先されます。どの設定が効いているかは `git config --list --show-origin` で確認できます。
- **シェルの履歴**: 名前付きボリューム（`/commandhistory`）に保存するので、コンテナを作り直しても残ります。エイリアスは `gs`（`git status --short --branch`）、`gd`（`git diff`）、`gl`（`git log` の 1 行グラフ表示）です。
- **タイムゾーン**: ホストに環境変数 `TZ` があればその値、なければ `Asia/Tokyo` です。PHP の `date.timezone` は設定していないため、PHP の日付関数は従来どおり UTC です。

## 開発コマンド

コンテナ内のリポジトリルートで実行します。

```bash
composer check                 # 全テスト・静的解析・PSR-12 チェック
composer test                  # 全テスト
composer analyse               # PHPStan level 6（src と tests、baseline なし）
composer lint                  # PHP CS Fixer の変更内容を確認
composer format                # PSR-12 で整形
composer audit --locked        # 開発依存を含めて脆弱性を確認
composer check-platform-reqs
```

```bash
composer test -- tests/Reference/Basic
composer test -- tests/Reference/Examples/FizzBuzzTest.php
composer test -- tests/Reference/Patterns
composer test -- tests/Reference/Patterns/Strategy/PaymentStrategyTest.php
```

VS Code の **Tasks: Run Test Task** でも `composer check` を実行できます。
テストは Testing ビューからも探索・実行できます。PHPUnit 設定は `phpunit.xml` に集約しています。

## デバッグ

`src/Sample.php` の `add()` にブレークポイントを置き、Run and Debug で **Debug PHPUnit** を選択して F5 を押します。
PHP Debug と PHP は同じコンテナで動作するため、ホスト側へのポート転送やパスマッピングは不要です。

通常の CLI と CI では Xdebug はオフです。手動でデバッグする場合は **Listen for Xdebug** を開始してから実行します。

```bash
XDEBUG_MODE=debug XDEBUG_TRIGGER=1 php vendor/bin/phpunit --filter SampleTest
```

9003 はコンテナ内ループバック接続用です。アプリケーション用の 8080 ポートは使用していません。

## VS Code 拡張

コンテナには以下のみを自動導入します。CLI ツールのバージョンは `composer.lock` で固定し、エディターと CI で共有します。

| 拡張 ID | 用途・採用理由 |
| --- | --- |
| `bmewburn.vscode-intelephense-client` | PHP 補完・定義ジャンプ。基本機能は無料。組み込み PHP 補完は重複を避けて無効化 |
| `xdebug.php-debug` | Xdebug によるブレークポイント・変数確認 |
| `EditorConfig.EditorConfig` | 改行・インデント・末尾空白の統一 |
| `junstyle.php-cs-fixer` | ロック済み PHP CS Fixer を保存時に実行。整形はこの拡張に統一 |
| `SanderRonde.phpstan-vscode` | ローカル PHPStan によるプロジェクト解析。Pro 機能は使用しない |
| `recca0120.vscode-phpunit` | PHPUnit テスト探索・実行 |
| `ms-vsliveshare.vsliveshare` | Live Share のホスト。ゲストはホストのコンテナの拡張（補完・診断）を使う |

ホスト側には `ms-vscode-remote.remote-containers` と `ms-vsliveshare.vsliveshare`（ゲストとして参加する場合）を推奨しています。
Intelephense の有料機能を含め、有料ライセンスはこのワークフローに必須ではありません。
PHP_CodeSniffer / Psalm も一般的な選択肢ですが、今回は整形を PHP CS Fixer、型解析を PHPStan に統一しています。

以下は必要な場合のみ個人で追加してください。コンテナの必須設定には含めません。

- `GitHub.vscode-pull-request-github`：PR 操作
- `DavidAnson.vscode-markdownlint`、`streetsidesoftware.code-spell-checker`：文書支援
- `MS-CEINTL.vscode-language-pack-ja`：日本語 UI
- Composer 支援拡張：CLI と VS Code タスクで十分でない場合のみ、公開元・保守状況を確認して導入

テーマ、Excel 閲覧、Apache 支援、複数の Git 履歴拡張は既定から外しています。
拡張は Marketplace の公開元と更新状況を確認して更新してください。拡張自体は Composer の監査対象ではありません。

## 再現性と更新

`composer.lock` をコミットし、通常の導入には `composer install` を使います。
PHP と Composer のベースイメージは digest、Xdebug は Dockerfile の `XDEBUG_VERSION` で固定します。
GitHub CLI は Dockerfile の `GH_VERSION` / `GH_COMMIT`（とビルドに使う `golang` イメージの digest）で固定します。
OS パッケージはビルド時にセキュリティ更新を取得するため、再ビルドでパッチレベルが変わる場合があります。

Dependabot が Composer・Docker・GitHub Actions の更新 PR を週次で作成します。
Xdebug の固定値、GitHub CLI の `GH_VERSION` / `GH_COMMIT`（Dependabot は追従しません。`golang` イメージの digest だけが更新対象）と VS Code 拡張の互換性は手動で確認します。
更新時は以下を実施し、ロックファイルと検証結果を一緒にレビューします。

```bash
composer update
composer check
composer audit --locked
docker build --pull --no-cache -f .devcontainer/Dockerfile -t php-dev:local .
trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 1 php-dev:local
```

CI は同じ Dockerfile を amd64（`ubuntu-latest`）と arm64（`ubuntu-24.04-arm`）でビルドし、品質チェックと Composer / Trivy の脆弱性チェック、同梱ツール（Git / GitHub CLI / ホスト鍵 / Live Share の前提ライブラリ）の確認、`devcontainer.json` からの起動を行います。
Windows / macOS では、LF でのチェックアウトと、ホストの PHP 8.5 での `composer check` を実行します。
コンテナに開発依存は含めないため、Composer 依存は別途 `composer audit --locked` で確認します。
検出結果は無視せず、修正または期限付きの例外判断を行ってください。

TLS 検査プロキシがある環境では、信頼済みの CA バンドルを BuildKit secret `proxy_ca` として渡せます。
この secret は Xdebug の取得、`apk`、GitHub CLI のビルド（`github.com` からの clone と、Go のモジュールの取得・検証: `proxy.golang.org` / `sum.golang.org`）で使います。
証明書の検証は有効のままです。実行時の Composer にも環境に応じた CA を読み取り専用で渡してください。

```bash
docker build --secret id=proxy_ca,src=/path/to/trusted-ca-bundle.pem \
  -f .devcontainer/Dockerfile -t php-dev:local .
```

## サンプル

- `src/Reference/Basic`：変数・配列、制御構文、オブジェクト指向、関数型プログラミング
- `src/Reference/Examples`：FizzBuzz
- `src/Reference/Patterns`：Strategy、Decorator、Factory、Observer、Template Method
- `tests`：対応する PHPUnit テスト

学習用の `OOPConcepts.php` は複数の型を一つにまとめています。このファイルは Composer の classmap に明示して直接の型参照も解決します。

### 未修正の脆弱性が見つかった場合

HIGH / CRITICAL は修正版の有無にかかわらず CI を失敗させます。まずベースイメージ・OS パッケージ・依存を更新して再検査します。
修正が提供されていない場合も、無関係な PR ごとに検査を無効化せず、対応用の PR で次を記録してレビューします。

1. CVE、影響を受けるパッケージと版、修正版の有無、実際に到達可能な攻撃経路を調査する。
2. 継続利用が必要な理由、緩和策、対応担当者、追跡 Issue、再確認日を明記する。
3. 承認された例外のみ `.trivyignore.yaml` の `vulnerabilities` に追加し、`id`、`statement`（理由と Issue）、`expired_at`（期限、原則 14 日以内）を必須とする。CVE 全体の例外になるため対象パッケージと影響範囲も理由に書く。
4. 修正版が出たら更新と同時に例外を削除する。期限切れの例外は Trivy が適用しないため、CI は再び失敗する。

CI とローカルで同じ設定を読み込むには、以下で実行します。現在の例外リストは空です。

```bash
trivy --config .trivy.yaml image --scanners vuln --severity HIGH,CRITICAL --exit-code 1 php-dev:local
```

### 非 root での追加パッケージ

コンテナには sudo を導入していません。継続して必要なパッケージは Dockerfile の最終ステージの `apk add` に追加して再ビルドし、変更を共有・再監査してください。
ワークスペースはクローン先のフォルダ名にかかわらず `/workspaces/devcontainer-php` にマウントします。
コンテナ固有の PHP 実行パスは DevContainer の VS Code 設定に限定し、ホスト側のワークスペース設定には指定していません。

## 初期化に失敗した場合

初期化時には Composer の厳密な検証と `composer check-platform-reqs --lock` を実行します。スキーマ・メタデータ・ロックの問題は Composer の実際の出力に従って修正してください。
PHP の版や拡張の要件はロックファイルから検証します。これらはファイル間の整合性と環境要件のチェックであり、両ファイルが現在の Git ブランチ由来であることまでは保証しません。

`composer.json` と `composer.lock`、コンテナイメージは同じブランチの構成に揃えてください。
`^9.0` の要求に対してロックが `11.5.55` というエラーは、異なる構成の Composer ファイルが混在していることを示します。
`root` のシェル、`Cannot load Xdebug - it was already loaded`、`host.docker.internal:9003` への自動接続警告は旧コンテナ設定を使用している手掛かりです。
現在の構成は PHP 8.5 / PHPUnit 13 / `vscode` ユーザーで、通常時は Xdebug 無効です。

1. ホスト側で `git branch --show-current` と `git status --short --untracked-files=all` を確認します。未マージの変更は `main` には含まれません。
2. ローカルの変更を保存します。旧ブランチで生成された未追跡・無視対象の `composer.lock` がある場合は、リポジトリ外へバックアップしてから、利用するブランチへ切り替えます。
3. 追跡対象の Composer ファイルをローカルで変更している場合は差分を確認し、必要な変更を保存したうえで、同じコミットの `composer.json` と `composer.lock` に揃えます。初期化のためだけに `composer update` を実行してロックを変更しないでください。
4. **Dev Containers: Rebuild Container** を実行します。既存コンテナの再接続だけでは Dockerfile の変更は反映されません。
5. 初期化ログを確認します。失敗した場合は原因を解消してから、コンテナ内で以下を再実行できます。

```bash
sh .devcontainer/post-create.sh
composer test -- tests/Reference/Basic
```

`phpunit` のグローバルコマンドや alias は不要です。`composer test` または `./vendor/bin/phpunit` を使います。
テスト対象は実装の `src/Reference/Basic` ではなく、`tests/Reference/Basic` です。

ツールのキャッシュは `.cache/` に集約しています。旧構成で生成される `.php-cs-fixer.cache`、`.phpunit.cache`、`.phpstan.cache` も Git と Docker の対象から除外します。
ignore 設定は未追跡ファイルに適用されます。すでに追跡されているファイルは別途確認が必要で、この変更で既存ファイルを削除することはありません。
