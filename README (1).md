# Simulateur immobilier — Carnet

Petit outil personnel (une seule page HTML, sans backend) pour simuler :
- vos salaires (CHF → EUR, charges sociales suisses)
- votre capacité d'emprunt et les frais de notaire
- votre reste à vivre mensuel
- plusieurs scénarios de biens à comparer

Aucune donnée n'est envoyée à un serveur : tout est calculé et stocké
**dans le navigateur** (via `localStorage`), sur l'appareil que vous utilisez.

## Déployer sur GitHub + Vercel

### 1. Créer le dépôt GitHub
```bash
cd simulateur-immo-repo
git init
git add .
git commit -m "Simulateur immobilier"
git branch -M main
git remote add origin https://github.com/<votre-utilisateur>/simulateur-immo.git
git push -u origin main
```
(Créez d'abord le dépôt vide sur github.com si ce n'est pas déjà fait.)

### 2. Déployer sur Vercel
Deux options, au choix :

**Option A — via le site vercel.com**
1. Connectez-vous sur [vercel.com](https://vercel.com) avec votre compte GitHub
2. « Add New… » → « Project » → sélectionnez le dépôt `simulateur-immo`
3. Aucune configuration nécessaire (site statique, un seul `index.html`) → « Deploy »
4. Vercel vous donne une URL du type `simulateur-immo.vercel.app`

**Option B — via la CLI Vercel**
```bash
npm i -g vercel
cd simulateur-immo-repo
vercel
```
Suivez les invites (connexion, nom du projet), puis `vercel --prod` pour la mise en production.

### 3. Sur votre téléphone
Ouvrez l'URL Vercel dans Safari/Chrome, puis **« Ajouter à l'écran d'accueil »**
pour un accès en un tap, façon application.

## Notes techniques
- Fichier unique `index.html` (HTML + CSS + JS), aucune dépendance à installer
- Stockage : `localStorage` du navigateur — propre à chaque appareil/navigateur.
  Si vous changez de téléphone ou videz les données du site, l'historique
  des scénarios est perdu (pas de synchronisation entre appareils).
- Taux de change CHF→EUR : saisi manuellement (voir note dans l'app) —
  une tentative d'actualisation en direct est présente mais non garantie
  selon les restrictions réseau du navigateur/site.
- Barèmes utilisés (à vérifier/actualiser chaque année) :
  droits de mutation, barème des émoluments notariaux, taux AVS/AI/APG
  (5,3 %) et assurance chômage (1,1 %, plafond 148 200 CHF/an) — valeurs 2026.
