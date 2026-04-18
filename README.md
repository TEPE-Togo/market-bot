# 🛍️ MarketBot — Test Technique Stagiaire Full Stack

> **Poste visé :** Stagiaire Développeur Full Stack  
> **Stack attendue :** Next.js · Tailwind · FastAPI · PostgreSQL · Redis · Docker  
> **Soumission :** Fork ce repo → développe → envoie le lien de ton repo à [recrutement@karaba.africa]

---

## Contexte

Karaba permet à des petits commerçants de gérer leurs ventes via des bots WhatsApp conversationnels. L'idée centrale : le client n'utilise pas une app ni un site — il commande **en répondant à des messages**, comme dans une vraie conversation.

Ton mission : construire **MarketBot**, une plateforme mini e-commerce avec deux faces :

- Un **dashboard admin** (Next.js) pour que le commerçant gère son catalogue
- Une **interface de commande conversationnelle** (simulateur de bot) pour que le client passe commande étape par étape, comme sur WhatsApp

---

## Ce que tu vas construire

### 🖥️ Dashboard Admin (Frontend — Next.js)

#### Catalogue produits
- Créer / modifier / supprimer un produit (`nom`, `description`, `prix`, `stock`, `image_url`, `categorie`)
- Lister les produits avec filtres par catégorie et statut stock
- Activer / désactiver un produit (produit inactif = invisible dans le bot)

#### Gestion des commandes
- Liste des commandes reçues avec statut (`en_attente`, `confirmée`, `livrée`, `annulée`)
- Détail d'une commande (produits, quantités, client, total, QR code)
- Changer le statut d'une commande

#### Dashboard synthèse
- Nombre de commandes du jour / de la semaine
- Chiffre d'affaires total
- Produits les plus commandés (top 3)

---

### 💬 Interface de Commande Conversationnelle (Frontend — Next.js)

Une page publique accessible via `/bot` ou `/shop` qui **simule une conversation WhatsApp** :

Le flow obligatoire :

```
Bot  → "Bienvenue chez [Nom boutique] ! Que souhaitez-vous faire ?"
        [1] Voir le catalogue  [2] Suivre ma commande

# Si l'utilisateur choisit "Voir le catalogue" :
Bot  → Liste des catégories disponibles (boutons)
Bot  → Liste des produits de la catégorie choisie (nom + prix)
Bot  → "Quel produit vous intéresse ? (entrez le numéro)"
Bot  → "Combien d'exemplaires ?"
Bot  → "Récapitulatif : X x ProduitA = XXXX FCFA. Confirmer ?"
        [Oui] [Non, modifier]
Bot  → "Votre nom ?"
Bot  → "Votre numéro WhatsApp ?"
Bot  → "Commande enregistrée ✅ Voici votre QR code de confirmation."
        [Affichage QR code]

# Si l'utilisateur choisit "Suivre ma commande" :
Bot  → "Entrez votre numéro de commande"
Bot  → Affiche le statut actuel de la commande
```

**Points importants :**
- L'interface doit ressembler visuellement à une conversation (bulles, avatar bot, scroll)
- Chaque étape est une réponse API — le frontend ne connaît pas le flow, il envoie une réponse et reçoit la prochaine étape
- La session de conversation est maintenue côté serveur (Redis)

---

### ⚙️ API Backend (FastAPI)

#### Endpoints catalogue & commandes (admin)
```
GET    /admin/products              → liste produits
POST   /admin/products              → créer produit
PUT    /admin/products/{id}         → modifier produit
DELETE /admin/products/{id}         → supprimer produit
GET    /admin/orders                → liste commandes (filtres: status, date)
GET    /admin/orders/{id}           → détail commande
PUT    /admin/orders/{id}/status    → changer statut
GET    /admin/stats                 → stats dashboard
```

#### Endpoints bot conversationnel (public)
```
POST   /bot/session                 → démarre une nouvelle session → retourne session_id + premier message
POST   /bot/session/{id}/reply      → envoie une réponse → retourne le prochain message bot
GET    /bot/orders/{order_id}       → statut d'une commande (pour le suivi)
```

La logique du flow conversationnel vit entièrement dans le backend. Le frontend se contente d'envoyer les réponses et d'afficher ce qu'il reçoit.

#### QR Code
À la confirmation d'une commande, générer un QR code contenant : `order_id` + `client_phone` + `total`. Retourner le QR en base64.

---

## Fonctionnalités bonus _(non obligatoires, mais appréciées)_

- [ ] Auth admin (JWT) pour protéger le dashboard
- [ ] Upload d'image produit (stockage local ou Cloudinary)
- [ ] Export CSV des commandes
- [ ] Webhook sortant à la confirmation de commande (simule l'envoi WhatsApp)
- [ ] Page de scan QR code pour le commerçant (valider une commande à la livraison)
- [ ] Tests backend (pytest)
- [ ] CI GitHub Actions

---

## Ce qu'on évalue

| Critère | Points |
|---|---|
| Fonctionnalités obligatoires livrées | 30 |
| Architecture et qualité du code (front + back) | 20 |
| Flow conversationnel cohérent et session Redis | 15 |
| Docker Compose qui fonctionne du premier coup | 15 |
| UI/UX du dashboard et du simulateur | 10 |
| Bonus | +10 |

---

## Contraintes techniques

- **Frontend :** Next.js (App Router recommandé) + Tailwind CSS + TypeScript recommandé
- **Backend :** FastAPI + SQLAlchemy + Alembic + PostgreSQL
- **Sessions conversationnelles :** Redis obligatoire
- **Docker Compose** obligatoire : `docker compose up` doit tout lancer (frontend + API + DB + Redis)
- Node.js 18+ / Python 3.11+

---

## Structure de repo attendue

```
marketbot/
├── frontend/
│   ├── app/
│   │   ├── admin/
│   │   └── bot/
│   ├── components/
│   └── ...
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   │   └── bot_flow.py     # logique conversationnelle
│   │   └── main.py
│   ├── alembic/
│   └── ...
├── docker-compose.yml
└── README.md
```

---

## Comment soumettre

1. **Fork** ce repository
2. Développe sur ta propre branche ou directement sur `main`
3. Assure-toi que `docker compose up` démarre tout sans erreur
4. Ton README doit inclure : URL du dashboard, URL du bot, identifiants admin de test
5. Envoie le lien de ton repo GitHub à **recrutement@karaba.africa** avec en objet : `[STAGE FULLSTACK] Ton Nom`

> ⚠️ Un repo sans Docker Compose fonctionnel, sans simulateur conversationnel opérationnel, ou sans README de lancement sera automatiquement écarté.

---

## Questions ?

Ouvre une **GitHub Issue** sur ce repo. On répond sous 48h.
