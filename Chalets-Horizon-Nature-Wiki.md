## url
- splash: https://chaletshorizonnature.com/
- home: https://chaletshorizonnature.com/fr/accueil
- admin: https://api.chaletshorizonnature.com/admin

## Firewall rules
### inbound
- SSH TCP 22

### outbound
- Strapi TCP 1337
- HTTP TCP 80
- HTTPS TCP 443
- Github hook TCP 8080

## nginx config
#### default fallback page
`/var/www/chaletshorizonnature.com/html/index.html`

#### global config
`/etc/nginx/nginx.conf`

#### site config
`/etc/nginx/sites-available/chaletshorizonnature.com`

#### sites enabled
`/etc/nginx/sites-enabled`

example:
```
sudo ln -s /etc/nginx/sites-available/your_domain /etc/nginx/sites-enabled/
```

#### test nginx
```
sudo nginx -t #test config
systemctl status nginx # status
```

#### restart nginx
```
sudo systemctl restart nginx
```

## Github webhook

doc: https://www.digitalocean.com/community/tutorials/how-to-use-node-js-and-github-webhooks-to-keep-remote-projects-in-sync

script location (on the digital ocean server): `~/NodeWebhooks/webhook.js`

#### Webhook service status
```
sudo systemctl status webhook # see service status
journalctl -u webhook.service # see logs
```

## PM2 config

location on the digital ocean server: `~/ecosystem.config.js`

## Run an optimized frontend build
```
NODE_ENV=production NODE_OPTIONS=--max_old_space_size=1536 yarn build --minify
```
