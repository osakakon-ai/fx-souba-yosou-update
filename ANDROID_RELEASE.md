# FX相場予想のAndroid更新手順（Dots・作業担当者向け）

アプリの「設定」→「アップデートを確認・実行」で受け取れる更新を作る手順です。配布はこのリポジトリの `main` を使います。

## 1. 配布中の版と作業環境を確認

- [latest.json](latest.json) の `versionCode`、`versionName`、`apkUrl`、`sha256` を読み、`apkUrl` から現行APKを取得します。取得したファイルのSHA-256を照合し、現行版のパッケージ名と署名証明書のSHA-256を控えます。
- 所有者からアクセスを付与されたAndroid開発リポジトリで、既存のリリースワークフローを確認します。2026年12月時点のワークフローは、ビルド入力を展開し、JavaソースとGradle設定などの差し替えを適用してから、JDK 17、Gradle 8.9、Android SDK 35で `gradle :app:assembleRelease` を実行します。署名は既存のリリース経路を使います。
- **配布中の版の変更がすべてソースに反映されていることを確認してください。** 直近の変更が別のパッチで管理されている場合は、所有者の作業環境から該当パッチを揃え、古い開発ブランチの状態からそのままリリースしないようにします。仕様書やPythonの検証用ZIPは、Androidソースに実装してビルドする必要があります。

## 2. 実装して署名済みAPKを作る

1. 最新版のソースへ変更を加え、既存の画面・設定・履歴に対する影響を確認します。使用する `applicationId` は `com.konchan.chappyfx` です。
2. 新しい `versionCode` を `latest.json` の値より大きくし、表示用の `versionName` も更新します。APKのファイル名は `FX-Souba-Yosou-<versionName>.apk` にします。
3. 既存版と同じリリース鍵で署名します。署名鍵・パスワード・トークンは管理された署名環境で扱い、チャット、コミット、ログ、作業成果物に載せないでください。
4. **実際に配布するAPK**を検査します。ソースのテストに加え、APKに変更したクラスと呼び出し先が揃っていることを確認します。差分ビルドでは、呼び出し先のクラスに古い実装が混ざると、コンパイルが成功しても端末で `NoSuchMethodError` が起きます。
5. 実機またはエミュレーターが使える場合は、旧版へ検証用の履歴や設定を保存してから、新版を上書きし、起動・データ引き継ぎ・変更箇所を確認します。テストできなかった項目は公開時に明記します。

```sh
aapt dump badging old.apk | sed -n '1p'
aapt dump badging new.apk | sed -n '1p'
apksigner verify --verbose --print-certs old.apk
apksigner verify --verbose --print-certs new.apk
sha256sum new.apk
```

新旧のパッケージ名と署名証明書のSHA-256が完全に一致し、新版の `versionCode` が大きいことを確認します。ファイルのSHA-256と署名証明書のSHA-256は別の値です。

## 3. GitHub経由でアプリ内更新を公開

1. このリポジトリの `main` に、まず版番号付きAPKだけを置きます。
2. `https://raw.githubusercontent.com/osakakon-ai/fx-souba-yosou-update/main/FX-Souba-Yosou-<versionName>.apk` からAPKをダウンロードし、ローカルで検査したファイルとSHA-256が一致すること、および署名が有効であることを確認します。
3. `latest.json` の4項目を新版に更新します。`versionCode` はJSONの数値、`versionName`、`apkUrl`、`sha256` は文字列です。`apkUrl` には手順2で実際に取得できたURL、`sha256` には取得したAPKファイルのSHA-256を入れます。固定名の `FX-Souba-Yosou.apk` も同じ新版のバイト列に更新します。
4. 公開側の `latest.json` を再取得し、バージョン、APK URL、ダウンロードしたAPKのハッシュを照合します。ここまで確認してから、利用者に公開した版と「設定」→「アップデートを確認・実行」の案内を伝えます。

GitHub連携が使える場合は、APKをバイナリのblobとして作成し、ツリーとコミットを組んで反映できます。版番号付きAPKの配置と、更新情報・固定名APKの切り替えは別コミットにします。作業中に `main` が進んだ場合は最新版を読み直し、強制更新は避けます。

## Dotsで環境が揃わない場合

ビルド用ソース、Androidビルド環境、従来の署名経路、このリポジトリへの書き込み権限のうち、具体的に何が不足しているかを確認します。利用できる承認済みの開発環境に引き継げるよう、変更したソースや差分、検証結果、残っている工程を揃えます。署名・取得確認を通過した更新APKを用意できるまでは、配布中の `latest.json` と固定名APKを維持します。
