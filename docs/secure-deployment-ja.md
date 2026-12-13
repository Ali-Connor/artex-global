# ARTEX 安全構築・運用ガイド（社内向け）

> 対象: 本リポジトリ（ARTEX Global Edition のフォーク）を、**許可を得たペネトレーションテスト**に使うための構築・運用手順。
> 前提: 本書の手順は、リポジトリのソースコードを調べた結果をもとにまとめたもの。実際に動かして確かめてはいないため、各手順は自社の検証環境で確認してから使うこと。

---

## 0. 基本方針

ARTEX は、LLM が自分で判断して任意の Bash コマンドを実行する、自律型の攻撃ツールである。ソースコードを確認した結果、次のことがわかっている。

| 項目 | 確認結果 |
|---|---|
| 収集した情報を隠れて外部へ送る機能 | **なし**（ソースコード、依存ライブラリ `Autumn-27/norma` v0.4.3、git 履歴、CI を確認済み） |
| 想定どおりに外部へ送られるもの | LLM の提供元（調査内容のすべて）、利用者が設定した通知先、Web 検索（初期状態ではオフ）、GitHub（更新の確認だけ） |
| テスト範囲（許可された攻撃対象）の制限 | **システムとして強制されていない**。プロンプトで指示しているだけで、エージェントが自分で範囲を広げられる |
| 破壊的な操作を止める仕組み | 正規表現による文字列一致だけで、すり抜けられる。「データ持ち出しパイプ」の遮断ルールは初期状態で無効 |
| 実行権限 | コンテナ内で root として動く。Docker を使わない起動方法では、ホストの OS 上で直接実行される |
| 配布物 | `docker-compose.yml` は他人が公開しているイメージ `ghcr.io/jiwoochris/artex-global:latest` を使う。自動更新の取得元は、すでにアクセスできない `Autumn-27/artex` に固定されている |

**このため、ツール内部の安全機能には頼らず、ネットワークと実行環境の側で制限をかける。** 主な原則は次の3つ。

1. **自分でビルドしたバイナリだけを使う**（公開イメージや自動更新は使わない）
2. **外向きの通信は許可リスト方式にする**（テスト対象と LLM の API 以外への通信はすべて遮断する）
3. **使い捨ての隔離環境で動かし、人が監視する**

---

## 1. リポジトリの管理（フォークからの独立）

### 1.1 なぜ独立させるか
- 公開リポジトリをフォークすると、**フォーク側も公開リポジトリのまま**で、非公開にできない。社内の設定、対象の情報、遮断ルールなどをコミットすると外部から見えてしまう。
- フォークの関係が残っていると、誤って元のリポジトリへプルリクエストを送ったり、元のリポジトリの変更を確認せずに取り込んだりするおそれがある。
- 元のリポジトリ `jiwoochris/artex-global` も、さらにその元の `Autumn-27/ARTEX`（現在はアクセスできない）も、管理者は社外の第三者である。今後の変更は、**社内でレビューしてから取り込む**形にするのが望ましい。

### 1.2 手順（新しい非公開リポジトリへ移す）
```bash
# 1) GitHub で新しい「非公開」リポジトリ（例: <org>/artex-internal）を空の状態で作る

# 2) 全ブランチとタグをそのまま移す
git clone --mirror https://github.com/Ali-Connor/artex-global.git
cd artex-global.git
git push --mirror https://github.com/<org>/artex-internal.git

# 3) 移行を確認できたら、元の公開フォークはアーカイブまたは削除する
```
別の方法として、GitHub サポートにフォーク関係の解除（Detach fork）を依頼することもできる。ただし、その場合もリポジトリは公開のままなので、あらためて非公開に設定し直す必要がある。

### 1.3 独立させた後のルール
- **ライセンス（AGPL-3.0）を守る**：`LICENSE` と、元の作者・元のリポジトリの表記を削除しない。社内で使うだけなら問題ないが、改変した版を社外の利用者にネットワーク越しで提供する場合は、その利用者にソースコードを公開する義務がある。
- 元のリポジトリの変更を取り込むときは、差分を確認してから手動で取り込む（`git remote add upstream ...` → 差分を確認 → 必要な部分だけ取り込む）。
- `main` ブランチを保護し、変更はレビューを必須にする。
- `.env`、`data/`、テスト結果、証跡は**絶対にコミットしない**（`.gitignore` に含まれていることを確認する）。

---

## 2. 実行環境の準備

### 2.1 専用 VM
- 案件ごとに、**使い捨てできる専用の VM** を用意する。社内ネットワーク、業務用の端末、クラウドの管理権限からは切り離す。
- VM には、ほかの認証情報（SSH 鍵、クラウドの認証情報など）を置かない。
- 作業前にスナップショットを取り、作業後はその状態に戻すか VM を破棄する。
- **`install.sh`、`start.sh`、`start.bat` でホストの OS 上に直接起動する方法は使わない。**

### 2.2 自分でビルドする
```bash
git clone https://github.com/<org>/artex-internal.git
cd artex-internal
git checkout <レビュー済みのコミットまたはタグ>      # バージョンを固定する

# フロントエンド
cd web && npm ci && npm run build:static && cd ..
mkdir -p server/webui && cp -r web/out server/webui/dist

# バックエンド（Go 1.26 以上）
CGO_ENABLED=0 GOARCH=amd64 go build -tags embedui -o dist/amd64/artex ./cmd/artex

# イメージ
docker build -t artex:local .
```

補足:
- `Dockerfile` は `@playwright/mcp@latest` などのように npm パッケージをバージョン指定なしで入れているため、ビルドのたびに中身が変わり得る。可能であればバージョンを固定しておく。
- `go.sum` によって、Go の依存ライブラリは改ざんされていないことが保証される。

---

## 3. コンテナ構成

### 3.1 `.env`
```dotenv
POSTGRES_USER=artex
POSTGRES_PASSWORD=<推測されにくい長いランダム値>
POSTGRES_DB=artex

# LLM（社内で運用する LLM か、契約上データ送信が認められている提供元を使う）
ARTEX_LLM_PROVIDER=
ARTEX_LLM_MODEL=
ARTEX_LLM_BASE_URL=
ARTEX_LLM_PROXY=http://<送信用プロキシ>:3128     # 4.2 を参照

ARTEX_BIND=127.0.0.1                # 外部に公開しない
ARTEX_ADMIN_PASSWORD=<推測されにくいパスワード（初回起動後は削除してよい）>
ARTEX_CORS_ORIGINS=
```
`.env` のパーミッションは `chmod 600 .env` にしておく。

### 3.2 `docker-compose.override.yml`
`docker-compose.yml` は書き換えず、上書き用のファイルで次の設定を加える。

```yaml
services:
  artex:
    image: artex:local            # 自分でビルドしたイメージを使う（外部のイメージは使わない）
    pull_policy: never
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - NET_RAW                   # nmap の SYN スキャンや ping に必要。不要なら外す
      - CHOWN
      - DAC_OVERRIDE
      - SETUID
      - SETGID
    pids_limit: 1024
    mem_limit: 8g

networks:
  default:
    ipam:
      config:
        - subnet: 172.30.0.0/24   # 4.1 の通信制限ルールで指定するため、サブネットを固定する
```
- `cap_drop` を指定すると、一部のツールが動かなくなる可能性がある。練習用の環境で動作を確認してから使うこと。
- コンテナを root 以外のユーザーで動かす（`user:` を指定する）と、より安全になる。ただし、Playwright のブラウザが `/root` 配下にインストールされているため、`Dockerfile` の調整が必要になる。

---

## 4. 外向き通信の制限（最も重要）

### 4.1 コンテナからの外向き通信を許可リスト方式にする
ホスト（VM）の `DOCKER-USER` チェーンに次のルールを設定する。これにより、**範囲外への攻撃と、データの外部送信を、ネットワークの段階で防ぐ**。

```bash
#!/usr/bin/env bash
# egress-allowlist.sh — 案件ごとに TARGETS を書き換えて実行する
set -euo pipefail
NET=172.30.0.0/24                      # 3.2 で固定したサブネット
TARGETS=("203.0.113.10" "198.51.100.0/28")   # ← 書面で許可を得た対象だけを書く
EGRESS_PROXY="10.0.0.5"                # LLM 用の送信プロキシ（4.2）
DNS="10.0.0.53"                        # 社内の DNS サーバー

iptables -F DOCKER-USER
iptables -A DOCKER-USER -m conntrack --ctstate ESTABLISHED,RELATED -j RETURN
iptables -A DOCKER-USER -s "$NET" -d "$NET" -j RETURN                       # PostgreSQL などコンテナ間の通信
for t in "${TARGETS[@]}"; do iptables -A DOCKER-USER -s "$NET" -d "$t" -j RETURN; done
iptables -A DOCKER-USER -s "$NET" -d "$EGRESS_PROXY" -p tcp --dport 3128 -j RETURN
iptables -A DOCKER-USER -s "$NET" -d "$DNS" -p udp --dport 53 -j RETURN
iptables -A DOCKER-USER -s "$NET" -d "$DNS" -p tcp --dport 53 -j RETURN
iptables -A DOCKER-USER -s "$NET" -j LOG --log-prefix "ARTEX-EGRESS-DROP " --log-level 4
iptables -A DOCKER-USER -s "$NET" -j DROP
```
このルールによって、次の通信もまとめて遮断される。
- GitHub（自動更新）
- 通知の送信先
- Web 検索
- 資産補完機能（`enrich`）が使う公開 DNS サーバー（1.1.1.1 や 8.8.8.8 など）への問い合わせ。対象のドメイン名が外部の DNS サーバーに漏れることも防げる。

**動作確認**：コンテナ内から許可していない宛先へ接続して、失敗することを確認する。
```bash
docker compose exec artex curl -m 5 https://example.com      # 失敗すれば正常
docker compose exec artex curl -m 5 http://<テスト対象>      # 成功すれば正常
```
遮断された通信は `journalctl -k | grep ARTEX-EGRESS-DROP` で確認できる。範囲外への通信を試みた形跡を調べるときに使う。

### 4.2 LLM 用の送信プロキシ
LLM の API は IP アドレスが変わることがあるため、宛先ドメインで制限できるプロキシ（Squid など）を経由させる。
```conf
# /etc/squid/squid.conf（抜粋）
acl llm dstdomain api.anthropic.com api.openai.com   # 実際に使う接続先だけを書く
acl CONNECT method CONNECT
http_access allow CONNECT llm
http_access deny all
```
ARTEX 側では、`ARTEX_LLM_PROXY`（または設定画面の LLM 用プロキシ）にこのプロキシを指定する。

---

## 5. 起動と初期設定

```bash
docker compose up -d
docker compose logs -f artex          # 起動したことを確認する
# 作業端末からは SSH のポートフォワーディングで接続する
ssh -L 8787:127.0.0.1:8787 <VM>
# → ブラウザで http://localhost:8787 を開く
```

Web 画面では、次のとおり設定する。

| 設定項目 | 推奨 |
|---|---|
| 管理者アカウント | 推測されにくいパスワードを設定し、管理者は最小限の人数にする（管理者はカスタムツールや MCP の設定から任意のコマンドを実行できる） |
| システムの更新 | **使わない**。更新はリポジトリの更新とビルドのやり直しで行う |
| 通知チャネル | 登録しない |
| Web 検索 | オフ（初期値） |
| トラフィック記録・LLM 記録 | 証跡として必要なときだけオンにする（作業後に削除する。7 を参照） |
| MCP サーバーとカスタムツール | 必要なものだけを登録する。外部 URL を指定する MCP は使わない |
| 遮断（インターセプト）ルール | 下の 5.1 を参照 |

### 5.1 遮断ルールの強化
- **[内置] 数据外泄管道（データ持ち出しパイプ）を有効にする。**
- 組み込みのルール（破壊的コマンド、DROP や TRUNCATE、DELETE、`/wipe` など）が有効になっていることを確認する。
- 次のような **ask（人の承認を待つ）ルール**を追加する。例:
  - `(?i)\b(INSERT|UPDATE|ALTER|GRANT)\b` → ask
  - `(?i)-X\s*(POST|PUT|PATCH)|--data|\bmethod\s*[:=]\s*['"](POST|PUT|PATCH)` → ask（POST などで対象のデータを書き換える操作）
  - `(?i)\b(shutil\.rmtree|os\.remove|find\s+\S+\s+.*-delete)\b` → deny
- 承認待ちの時間切れになったときの動作（timeout action）は **deny** にする。
- 遮断ルールは文字列の一致で判定するだけなので、すり抜けられる。**4 のネットワーク制限が主な防御で、遮断ルールは補助的なもの**と位置づける。

---

## 6. テストの実施

### 6.1 事前の準備
- [ ] 書面による許可（対象、期間、時間帯、禁止事項、緊急連絡先）
- [ ] 4.1 の `TARGETS` が、許可書に書かれた対象と一致している
- [ ] LLM の提供元にデータを送ってよいことを確認済み
- [ ] 練習用の環境（DVWA、OWASP Juice Shop など）で、エージェントの動きと遮断ルールの効果を確認済み

### 6.2 実施中
- タスクの説明には、**許可を得た対象だけ**を具体的に書く。会社名やルートドメインのように広い書き方はしない。
- 実行中は担当者が画面から離れない。セッションの進行、承認依頼（ask）、監査ログを確認する。
- 「範囲」画面に想定外のホストが追加されていないかを定期的に確認する。
- 対象から返ってくるコンテンツに、エージェントへの悪意ある指示が仕込まれている可能性がある（プロンプトインジェクション）。不審な動き（関係のない宛先への通信、認証情報の送信など）を見つけたら、すぐに止める。
- **緊急停止**：画面からタスクを停止する。止まらない場合は `docker compose stop artex` を実行し、必要に応じて `iptables -I DOCKER-USER -s 172.30.0.0/24 -j DROP` で通信を遮断する。

### 6.3 結果の扱い
- LLM が報告する脆弱性には、事実と異なるものが混ざる。報告書に載せる前に、人の手で再現して確認する。

---

## 7. テスト終了後
1. 報告書と必要な証跡を、社内の決められた保管場所へ移す。
2. ARTEX に残ったデータを削除する。対象はタスク、トラフィック記録、LLM 記録、`data/` ディレクトリ、PostgreSQL のボリューム。
   ```bash
   docker compose down -v      # PostgreSQL のボリュームも削除する
   rm -rf ./data
   ```
3. `journalctl -k | grep ARTEX-EGRESS-DROP` と監査ログを確認し、範囲外への通信を試みた形跡がないかを記録に残す。
4. VM を破棄するか、スナップショットの状態に戻す。LLM の API キーを案件ごとに発行している場合は、そのキーを無効にする。

---

## 8. 継続的な管理
- 元のリポジトリの変更を取り込むときは、次のファイルの差分を重点的に確認する。
  - 新しい外部通信を追加していないか：`notify/`、`selfupdate/`、`enrich/`、`agent/provider.go`、`go.mod`（特に `Autumn-27/norma` のバージョン）
  - 遮断ルールやテスト範囲の扱いを変えていないか：`db/db.go`
- ソースコードを改変して自動更新の機能を削除するか、更新の取得元を自社のリポジトリに変更することを検討する（`selfupdate/github.go` の `Repo`）。
- 本書の手順は、運用のたびに見直して更新する。
