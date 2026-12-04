# Cloudflare Quick Tunnel と GitHub Pages

ブラウザ → GitHub Pages (静的フロント) → Cloudflare Quick Tunnel → Compose `api:8000`。
API は Compose の専用ネットワーク内で公開し、共有リバプロへの接続は不要。
共通起動・URL 更新手順は `../web-publishing/README.md` に記載する。
`python3 ../web-publishing/scripts/quick-tunnels.py start japan-economic-dashboard` で起動・設定更新する。
トンネルの起動時同期は変数更新と同時に workflow の `api_base_url` 入力へ URL を渡し、
その配信の URL を固定する。
共通ランチャーが専用 tunnel override を指定するため、古い未追跡の
`docker-compose.override.yml` (共有ネットワーク用) は利用しない。

フロントは起動前に Pages の `config.json` を `cache: "no-store"` で取得する。
本番で取得・検証に失敗した場合は設定エラーを表示し、旧リバプロや localhost へ接続しない。
開発時は `VITE_API_BASE_URL` またはローカル API を使用する。

```json
{ "apiBaseUrl": "https://example-random.trycloudflare.com/api/v1" }
```

一時 URL はコミットしない。GitHub Repository Variable `QUICK_TUNNEL_URL` に
API ベース URL 全体 (末尾 `/api/v1`) を保存し、`deploy.yml` を実行する。
Pages workflow がビルド後の `dist/config.json` に値を書き込む。
未設定の場合も Pages は配信できるが、画面は API 未設定を明示する。
Tunnel を再作成すると URL が変わるため、変数更新と Pages 再デプロイが必要。
既に開いている画面は再デプロイ後に再読み込みする。

```bash
gh variable set QUICK_TUNNEL_URL --body "https://example-random.trycloudflare.com/api/v1" --repo reisun/japan-economic-dashboard
gh workflow run deploy.yml --repo reisun/japan-economic-dashboard --ref main
```

CORS は API が `https://reisun.github.io` を許可する。
Quick Tunnel の一時 URL を CORS の許可オリジンに追加する必要はない。
健康確認: `/api/v1/health/data-sources`。

## コンテナ起動時の自動同期

共通トンネル設定の反映後は、API と `quick-tunnel` を Docker Desktop などから起動すると、トンネルコンテナの起動処理が一度だけ公開 URL を取得し、API の疎通確認後に Pages の接続先を更新して再デプロイを要求する。`docker start` / `docker restart` も同じ動作となる。API だけを起動してもトンネルは起動しない。

常時監視・周期的な URL 同期は行わない。起動時の同期失敗時はトンネルを継続し、手動同期またはトンネル再起動で再試行する。Pages のデプロイ完了後に画面を再読み込みする。

```bash
# 起動済みトンネルの同期を手動で再試行
python3 ../web-publishing/scripts/quick-tunnels.py sync japan-economic-dashboard
```

共通イメージの反映・読み取り専用 gh 認証・起動ログの確認方法は、`../web-publishing/README.md` を参照する。
