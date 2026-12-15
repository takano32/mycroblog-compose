# mycroblog-compose

https://my.no32.tk/ の [mycroblog](https://mycroblog.dev/latest/operations/overview/)（ActivityPub のマイクロブログ。本体 `ghcr.io/mycroblog/my`、arm64）。
postgresql-compose の共有 PostgreSQL に相乗りさせて1プロセス（role = all）で動かす。形は本家の `deploy/docker/compose.yaml` に揃え、
DB だけ本家の `compose.postgres.yaml`（専用の postgres）の代わりに共有の1台を使う。

```sh
cd ~/opt/mycroblog-compose
docker compose up -d                                   # upgrade-check → schema → upgrade → my の順に起きる
curl -fsS http://127.0.0.1:10880/readyz                # {"status":"ok"}
docker compose run --rm --no-deps upgrade-check config check   # 設定の点検（production の既定）
docker compose logs -f my
```

- 版管理の外：`.env`（600。雛形は `.env.example`）、`secrets/`（700。`secrets/kek` は 644 でコンテナの uid 65532 が読む）。
- `MY_HOST=my.no32.tk` は ActivityPub の id に入り、DB に記録される。変えない。
- メディアは `./data` にバインド（`/data/blobs`、版管理の外）。持ち主はコンテナの uid 65532 で、作り直すときは補助コンテナで `chown -R 65532:65532` する（sudo は使わない）。名前付きボリュームは消えても困らないものだけに使う。
- メールは `none`、Web Push の VAPID 鍵は無し（`my config check` の警告はこの2つ）。登録は `registration_mode = invite`。

## 共有 PostgreSQL のロールとデータベース

ロール `my`（LOGIN、CONNECTION LIMIT 20、スーパーユーザーでない）と、その持ち物のデータベース `my`（PUBLIC から CONNECT と TEMPORARY を外す）。
拡張は要らない。パスワードは `.env` の `MYCROBLOG_DB_PASSWORD`（英数字だけ。URL に入るので）。作り直すときは
`~/opt/postgresql-compose/README.md`「データベースを足す」の形で、パスワードを引数に載せず標準入力の SQL で `psql -U postgres` に流す。
`MY_` で始まる名前は本体が設定として読むので、DB の名前とパスワードは `MYCROBLOG_` で始める（`MY_` だと `config check` が警告する）。

## Caddy

`~/opt/caddy-compose/Caddyfile` の `my.no32.tk` のブロックが 127.0.0.1:10880 へ渡す。
Caddy は host network なので、要求は docker-proxy を通って mycroblog_default のゲートウェイ 172.20.0.1 から届く（`ss -tn '( dport = :8080 )'` の送り元で見える）。
`MY_TRUSTED_PROXIES=172.20.0.1` はその1つだけを信じ、X-Forwarded-For のいちばん右の外の IP をログインや登録の回数制限の送り元にする。
172.16.0.0/12 のように広くすると、同じ範囲のほかのコンテナが X-Forwarded-For で送り元を騙れる。
`docker compose down` などで mycroblog_default を作り直すとサブネットが変わることがあるので、`docker network inspect mycroblog_default` のゲートウェイを見て .env を合わせる（外れると全員が Caddy の1つの IP として数えられ、制限を分け合う）。

## 最初の管理者

```sh
cd ~/opt/mycroblog-compose
docker compose exec my my admin create -username <名前> -email <アドレス>   # 端末ならパスワードを2回聞く（表示しない）
```

パスワードは引数や環境変数では渡せない（本家 Administrators and roles）。8〜128字。

## 控え

- DB：nilkani06 の夜の点検が週1回 `python3 -I ~/opt/hindsight-compose/scripts/dump-db.py --target my` を撃ち、`~/Backups/mycroblog/my-db-<UTC 時刻>.dump` を新しい2本だけ残す（`pg_restore --list` で読めたものだけ）。手で取るときも同じコマンド。版を上げる前の控えは下の「更新」の `my-<日時>.dump`（間引きにかからない）
- メディア：`./data` を tar（持ち主が 65532 なので補助コンテナで `docker run --rm -v "$PWD/data":/data:ro alpine tar -C /data -cf - . > ~/Backups/mycroblog/data-$(date +%Y%m%d%H%M).tar`）
- KEK：`secrets/kek`。控えは `~/Backups/mycroblog-kek/`（600、DB の控えと別の場所）。無いと復号できない

## 更新

```sh
cd ~/opt/mycroblog-compose
MY_MAINTENANCE=true docker compose up -d --no-deps --force-recreate my   # 書き込みを止める
docker exec postgresql pg_dump -U postgres -Fc my > ~/Backups/mycroblog/my-$(date +%Y%m%d%H%M).dump
# .env の MY_VERSION を上げる
docker compose pull
docker compose run --rm --no-deps upgrade-check
docker compose run --rm --no-deps schema schema apply -dry-run
docker compose up -d && curl -fsS http://127.0.0.1:10880/readyz
```

逆向きの移行は無い。戻すのは控えの `pg_restore --clean --if-exists` と前の版。
