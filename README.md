# Cloudflare SSH Action

Run a remote command over SSH through Cloudflare Access and Cloudflare Tunnel.

## Usage

```yaml
- uses: your-user/cloudflare-ssh-action@v1
  with:
    host: ${{ secrets.CI_DEPLOYMENT_HOST }}
    username: ${{ secrets.CI_RPI_USERNAME }}
    private-key: ${{ secrets.CI_RPI_SSH_KEY }}
    known-hosts: ${{ secrets.CI_RPI_SSH_KNOWN_HOSTS }}
    service-token-id: ${{ secrets.CF_ACCESS_CLIENT_ID }}
    service-token-secret: ${{ secrets.CF_ACCESS_CLIENT_SECRET }}
    command: docker exec idrive-backend python manage.py migrate
```

## Cloudflare setup

1. Publish a hostname on a connected Cloudflare Tunnel and configure its service as SSH, for example `ssh://localhost:22` if the connector and SSH server run on the same host. Verify that the connector can reach the SSH service.
2. Create a self-hosted Access application for that hostname. Add a `Service Auth` policy with an `Include` rule for the CI service token.
3. Set `CI_DEPLOYMENT_HOST` to the published hostname alone. Set `CF_ACCESS_CLIENT_ID` and `CF_ACCESS_CLIENT_SECRET` to the raw credentials for the active service token.

## Troubleshooting `websocket: bad handshake`

The WebSocket upgrade failed before SSH could authenticate. Compare the failed run's timestamp with your Access logs and the tunnel connector logs. An Access denial points to the application, policy, or token. An origin connection error in the connector logs points to the tunnel's SSH service address or the SSH server. If no request reaches the connector, verify the published hostname, tunnel connection, and zone WebSockets setting. [Cloudflare Tunnel troubleshooting](https://developers.cloudflare.com/tunnel/troubleshooting/#cloudflared-access-shows-an-error-websocket-bad-handshake)
