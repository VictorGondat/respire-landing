# respire-landing — Instructions Claude Code

## Projet

Landing page statique pour l'app macOS Respire (`respire.victorr.fr`).
Repo GitHub : `VictorGondat/respire-landing`

## Stack

- HTML + CSS + vanilla JS — zéro dépendance, aucune toolchain de build
- Tout inline dans `index.html` (CSS et JS inclus)

## Développement local

```bash
open -a Safari index.html      # Ouvrir dans Safari
# ou
python3 -m http.server 8080    # http://localhost:8080
```

## Lien de téléchargement — fonctionnement automatique

Le bouton "Télécharger" est connecté à l'API GitHub Releases du repo `VictorGondat/respire`.

Au chargement de la page, un script JS fetch :
```
https://api.github.com/repos/VictorGondat/respire/releases/latest
```

Il récupère l'URL du DMG et met à jour le bouton CTA + affiche la version.

**Rien à modifier dans la landing quand une nouvelle version de l'app sort** — c'est automatique.

## Déploiement VPS (`respire.victorr.fr`)

Clé SSH : `/Users/victor/.ssh/id_ed25519_victorr_vps`

### Première fois (setup complet)

```bash
# 1. Créer le dossier et le docker-compose sur le VPS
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
EOF

# 2. Copier le fichier HTML
scp -i ~/.ssh/id_ed25519_victorr_vps index.html root@187.77.167.156:/srv/respire-landing/

# 3. Démarrer le container
ssh -i ~/.ssh/id_ed25519_victorr_vps root@187.77.167.156 \
  "cd /srv/respire-landing && docker compose up -d"
```

### DNS (à faire une seule fois dans Hostinger)

Ajouter un enregistrement A :
```
respire.victorr.fr  →  187.77.167.156
```

### Mettre à jour le site (après modification de index.html)

```bash
scp -i ~/.ssh/id_ed25519_victorr_vps index.html root@187.77.167.156:/srv/respire-landing/
# Nginx sert le fichier statiquement — pas besoin de redémarrer le container
```

### Vérifier que le site est en ligne

```bash
curl -sSIL https://respire.victorr.fr
```

## Workflow de mise à jour

1. Modifier `index.html` localement
2. Tester avec `open -a Safari index.html`
3. Créer une branche `claude/respire-landing/<topic>`, commit, PR, merge
4. SCP le fichier sur le VPS (voir ci-dessus)

**Les versions de l'app (DMG) ne nécessitent aucune action sur ce repo** — le JS est dynamique.

## Structure

```
respire-landing/
├── index.html   # Page unique — tout le CSS et JS sont inline
├── CLAUDE.md    # Ce fichier
└── README.md    # Instructions techniques (déploiement)
```

## Ce qui NE change PAS sans discussion

- Le design global et la palette de couleurs (teal/violet/orange sur fond #080808)
- La structure one-pager (hero + 3 cards modes + footer)
- L'URL du repo source dans le script JS (`VictorGondat/respire`)
