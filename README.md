# portfolio-helm-website

A simple personal portfolio website built with Helm and deployed on Kubernetes.

## Games

`values.yaml` lists the games on [games.aidenharwood.uk](https://games.aidenharwood.uk). `templates/games/games.yaml` gives each one its hosting and `templates/games/portal.yaml` puts it on the portal. To add one, follow the README of [portfolio-games](https://github.com/aidenharwood/portfolio-games).

Cel Blade has its own templates, because it runs a database and several servers.

## Cloudflare Tunnel

Visitors reach the cluster through a [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) (`templates/cloudflared/cloudflared.yaml`). The cluster opens the connection, so the router forwards no web ports and the server can change address or network. Every address goes to Traefik, which picks the site from its Ingress.

A new subdomain needs a proxied CNAME to `<tunnel.id>.cfargotunnel.com`. A new game on games.aidenharwood.uk needs nothing.

The credentials are not in git. To replace them, make a tunnel with `cloudflared tunnel create`, set `tunnel.id` in `values.yaml`, and store its JSON file:

```sh
kubectl -n website create secret generic cloudflared-credentials --from-file=credentials.json=<file>
```
