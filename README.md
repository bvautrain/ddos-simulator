# Nexlayer DDoS Tester

Serveur Node.js avec une status page d'entreprise fictive pour simuler et observer un DDoS.

## Installation
```bash
npm install
```

## Démarrage

```bash
node server.js
# http://localhost:3000
```

Port personnalisable :
```bash
PORT=8080 node server.js
```

## Endpoints

| Route | Méthode | Description |
|---|---|---|
| `/` | GET | Interface web |
| `/status` | GET | Retourne `200` si ok, `503` si down |
| `/crash` | POST | Déclenche 30s de downtime |

## Déclencher une panne

Depuis PowerShell :
```powershell
Invoke-WebRequest -Uri http://<ip>:3000/crash -Method POST
```

Depuis curl :
```bash
curl -X POST http://<ip>:3000/crash
```

Le serveur répond `503` à toutes les requêtes pendant 30 secondes, puis reprend automatiquement. La status page détecte le changement en moins de 2 secondes.

## Fichiers

```
server.js    — serveur HTTP Node.js (aucune dépendance)
index.html   — status page servi par le serveur
```