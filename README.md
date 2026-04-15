# discrod_webhook
Discrodに通知を送るよ

## GitHub Actions reminder

- Workflow: `.github/workflows/reminder.yml`
- 実行時刻: 毎週金曜 21:00 JST（UTC `0 12 * * 5`）
- 送信内容: `@everyone 夜10時から勉強会だよ！`

### 必要な Secrets

リポジトリの `Settings > Secrets and variables > Actions` で、以下を作成してください。

- `DISCORD_WEBHOOK_URL`: Discord Webhook URL

### ローカルWebhookテスト

```bash
export DISCORD_WEBHOOK_URL='https://discord.com/api/webhooks/...'
curl -f -X POST \
  -H "Content-Type: application/json" \
  -d '{"content":"@everyone 夜10時から勉強会だよ！","allowed_mentions":{"parse":["everyone"]}}' \
  "$DISCORD_WEBHOOK_URL"
```
