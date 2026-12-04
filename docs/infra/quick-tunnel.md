# Cloudflare 固定トンネルと GitHub Pages

ブラウザ → GitHub Pages (静的フロント) → `https://japan-economic-dashboard.reisun.dev` → Compose `api:8000`。
API は Compose の専用ネットワーク内で公開し、共有リバプロへの接続は不要。
共通の初期設定・起動・認証手順は `../web-publishing/README.md` を参照する。
この文書のファイル名 `quick-tunnel.md` は既存リンクの互換性のため維持する。

## 固定の API 接続先

```json
{ "apiBaseUrl": "https://japan-economic-dashboard.reisun.dev/api/v1" }
```

`.github/workflows/deploy.yml` に上記の既定 URL を記録する。
`main` push または `workflow_dispatch` でビルド後の `dist/config.json` を生成し、Pages へ配信する。
`workflow_dispatch` の `api_base_url` で配信単位の HTTPS URL を明示的に上書きできる。
旧 Repository Variable `QUICK_TUNNEL_URL` は参照しない。生成された `config.json` はコミットしない。

フロントは起動前に `config.json` を `cache: "no-store"` で取得する。
本番で取得・検証に失敗した場合は設定エラーを表示し、旧リバプロや localhost へ接続しない。
開発時は `VITE_API_BASE_URL` またはローカル API を使用する。
既に開いている画面は Pages 再配信後に再読み込みする。

## 起動と停止

```bash
# プロジェクトのルートから実行。API とトンネルを明示的に起動
python3 ../web-publishing/scripts/named-tunnels.py start japan-economic-dashboard
# トンネルのみ停止。API とデータを維持
python3 ../web-publishing/scripts/named-tunnels.py stop japan-economic-dashboard
# 固定 URL の疎通確認後、Pages を明示的に再配信するときだけ実行
python3 ../web-publishing/scripts/named-tunnels.py sync japan-economic-dashboard
```

共通ランチャーはベース Compose と `web-publishing/tunnels/japan-economic-dashboard.yml` を明示して使用する。
古い未追跡の `docker-compose.override.yml` (共有ネットワーク用) は利用しない。
Compose のサービス名 `quick-tunnel` は互換性のため維持するが、実体は名前付きの固定トンネルである。

Docker Desktop の Start、`docker start`、`docker restart` でも同じ固定 URL に接続する。
起動時の URL 発行・GitHub 同期・Pages 再デプロイ、常時監視・周期同期は行わない。
`restart: "no"` とし、終了後やホスト再起動後に勝手に起動しない。
API の停止中は固定 URL でも利用できない。トンネルコンテナには専用の接続用トークンファイルだけを読み取り専用で渡し、Cloudflare 初期設定用 API トークンと GitHub 認証は渡さない。

## 疎通確認

```bash
curl https://japan-economic-dashboard.reisun.dev/api/v1/health/data-sources
```

CORS は API がブラウザの Pages オリジン `https://reisun.github.io` を許可する。
API の固定ホスト名を CORS の許可オリジンに追加する必要はない。
固定 URL が変わらない限り、コンテナの再起動に合わせた Pages 更新は不要。
