# skinnerbraun

Website for Skinner-Braun family. Domain TBD; no content yet.

| | |
|---|---|
| **Domain** | TBD |
| **Tech** | Static HTML/CSS (planned) |
| **SSL** | Not yet configured |
| **Served by** | nginx container via `Websites/` stack (not yet wired up) |

## Structure

```
skinnerbraun/
├── DocumentRoot/    # Web root — served directly by nginx when configured
└── drafts/          # Work in progress, not deployed
```

## To Activate

1. Register a domain and point DNS to the Vultr VM
2. Obtain SSL certificate: `certbot certonly -d <domain>`
3. Add a server block to `../nginx.conf`
4. Add a volume mount to `../portainer-stack.yml`
5. Redeploy the `websites-nginx` stack in Portainer

See `../README.md` for full stack documentation.
