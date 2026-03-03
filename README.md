# respire-landing

Landing page statique pour [Respire](https://respire.victorr.fr) — app macOS menu bar de respiration guidée.

## Stack

- HTML + CSS + vanilla JS — zéro dépendance, pas de build toolchain
- Tout inline dans `index.html`

## Développement local

```bash
# Ouvrir directement dans Safari (moteur WebKit, cohérent avec macOS)
open -a Safari index.html

# Ou via un serveur local (optionnel)
python3 -m http.server 8080
# → http://localhost:8080
```

## Déploiement sur le VPS (`respire.victorr.fr`)

Le site est servi par Traefik sur le VPS Hostinger.

### Prérequis VPS

Ajouter un container dans le Docker Compose de l'infra, ou créer un `docker-compose.yml` dédié dans `/srv/respire-landing/` sur le VPS.

### Déploiement manuel

```bash
# 1. Copier les fichiers sur le VPS
scp -i ~/.ssh/id_ed25519_victorr_vps index.html root@187.77.167.156:/srv/respire-landing/

# 2. (Première fois) Créer le container Nginx minimal
ssh -i ~/.ssh/id_ed25519_victorr_vps root@187.77.167.156 << 'EOF'
mkdir -p /srv/respire-landing
cat > /srv/respire-landing/docker-compose.yml << 'COMPOSE'
services:
  web:
    image: nginx:alpine
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
    networks:
      - vps-infra
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.respire.rule=Host(`respire.victorr.fr`)"
      - "traefik.http.routers.respire.tls.certresolver=letsencrypt"
      - "traefik.http.routers.respire.entrypoints=websecure"
      - "traefik.http.services.respire.loadbalancer.server.port=80"
    restart: unless-stopped

networks:
  vps-infra:
    external: true
COMPOSE
cd /srv/respire-landing && docker compose up -d
EOF
```

### DNS

Ajouter un enregistrement A dans Hostinger DNS :

```
respire.victorr.fr  →  187.77.167.156
```

### Mise à jour du site

```bash
scp -i ~/.ssh/id_ed25519_victorr_vps index.html root@187.77.167.156:/srv/respire-landing/
# Nginx sert le fichier statiquement — pas besoin de redémarrer le container
```

## Lien DMG

Le CTA `#download` est un placeholder. Quand le DMG est prêt :

1. Héberger le fichier `.dmg` (GitHub Releases, ou `/srv/respire-landing/`)
2. Remplacer `href="#download"` par l'URL directe du DMG dans `index.html`

## Structure

```
respire-landing/
├── index.html   # Page unique — tout le CSS et JS sont inline
└── README.md
```
