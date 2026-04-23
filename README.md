# 📋 Bons de commande & Factures - Outils

Application web pour encoder les bons de commande d'outils et les factures associées, avec séparation par département.

## ✨ Fonctionnalités

- 📝 Encodage des bons de commande (BDC)
- 🧾 Encodage des factures reçues (séparé du BDC)
- 🏢 Gestion multi-départements : Proximus OST, Proximus ACN, Orange, Unifiber, Fiberklar, Warehouse, Fleet
- 💰 Gestion montants HTVA / TVAC (calcul automatique TVA 21%)
- 👤 Traçage de l'agent commandeur et de l'agent réceptionnaire
- 📅 Suivi des dates de commande, facture et réception
- 🔍 Recherche et filtres (département, statut, fournisseur...)
- 📊 Tableau de bord avec statistiques par département
- ⚠️ Détection automatique des écarts BDC/Facture

## 🚀 Installation & Déploiement

### 1. Prérequis

- Compte [GitHub](https://github.com)
- Compte [Vercel](https://vercel.com) (gratuit)
- Compte [Supabase](https://supabase.com) (gratuit)
- [Node.js 18+](https://nodejs.org) installé localement (pour le test en local)

### 2. Configuration Supabase

1. **Créer un nouveau projet** sur [supabase.com](https://supabase.com)
2. Dans le tableau de bord de votre projet, allez dans **SQL Editor**
3. Copiez le contenu de `supabase/schema.sql` et exécutez-le
4. Allez dans **Project Settings → API** et notez :
   - `Project URL` → servira pour `NEXT_PUBLIC_SUPABASE_URL`
   - `anon public` key → servira pour `NEXT_PUBLIC_SUPABASE_ANON_KEY`

### 3. Tester en local

```bash
# Cloner ou extraire le projet
cd bon-commande-app

# Installer les dépendances
npm install

# Créer le fichier .env.local
cp .env.local.example .env.local
# Éditer .env.local avec vos valeurs Supabase

# Lancer en mode développement
npm run dev
```

Ouvrir http://localhost:3000

### 4. Déployer sur GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/VOTRE_USERNAME/bon-commande-app.git
git push -u origin main
```

### 5. Déployer sur Vercel

**Option A — via l'interface web (recommandé) :**

1. Allez sur [vercel.com/new](https://vercel.com/new)
2. Importez votre dépôt GitHub
3. Dans **Environment Variables**, ajoutez :
   - `NEXT_PUBLIC_SUPABASE_URL` = votre URL Supabase
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` = votre clé anon Supabase
4. Cliquez sur **Deploy**

**Option B — via la CLI :**

```bash
npm i -g vercel
vercel
# Suivre les instructions, puis ajouter les variables d'env dans le dashboard
```

Votre app sera disponible sur `https://votre-projet.vercel.app` 🎉

## 📂 Structure du projet

```
bon-commande-app/
├── app/                      # Pages Next.js (App Router)
│   ├── layout.tsx           # Layout avec navigation
│   ├── page.tsx             # Tableau de bord
│   ├── globals.css
│   └── orders/
│       ├── page.tsx         # Liste des BDC
│       ├── new/page.tsx     # Création d'un BDC
│       └── [id]/page.tsx    # Détail + encodage facture
├── components/
│   ├── OrderForm.tsx        # Formulaire BDC
│   ├── InvoiceForm.tsx      # Formulaire facture
│   └── DeleteOrderButton.tsx
├── lib/
│   ├── supabase-client.ts   # Client Supabase (browser)
│   ├── supabase-server.ts   # Client Supabase (server)
│   ├── types.ts             # Types TS et constantes
│   └── utils.ts             # Helpers (format, TVA)
├── supabase/
│   └── schema.sql           # Script de création de la DB
├── .env.local.example
├── package.json
└── README.md
```

## 🔐 Sécurité

L'application utilise par défaut la clé `anon` de Supabase avec une politique RLS permissive (tout le monde peut lire/écrire). Pour une utilisation en production :

1. **Activez l'authentification** Supabase (email/password ou OAuth)
2. **Restreignez les policies RLS** dans `schema.sql` pour n'autoriser que les utilisateurs authentifiés
3. Ajoutez un **middleware d'authentification** dans Next.js

Exemple de policy restrictive :

```sql
DROP POLICY "Enable all access for all users" ON orders;

CREATE POLICY "Authenticated users can read"
  ON orders FOR SELECT
  TO authenticated
  USING (true);

CREATE POLICY "Authenticated users can insert"
  ON orders FOR INSERT
  TO authenticated
  WITH CHECK (true);
```

## 🛠️ Personnalisation

### Modifier les départements

Éditez `lib/types.ts`:
```ts
export const DEPARTMENTS = ['Dept1', 'Dept2', ...] as const;
```

Et mettez à jour la contrainte CHECK dans `supabase/schema.sql`.

### Modifier le taux de TVA

Éditez `lib/utils.ts` :
```ts
export const DEFAULT_VAT_RATE = 0.21; // 21% par défaut
```

## 📝 Utilisation

### Créer un bon de commande

1. Cliquer sur **Nouveau BDC**
2. Remplir les informations de la commande (département, fournisseur, agent, date, montants)
3. Enregistrer

### Encoder la facture

1. Ouvrir le BDC concerné depuis la liste
2. Descendre à la section **Encodage de la facture**
3. Remplir n° facture, dates, agent réceptionnaire, montants
4. Le statut passe automatiquement à "Facturé" quand vous ajoutez un n° de facture

### Marquer comme payé

Dans le formulaire BDC, changer le **Statut** en "Payé".

## 📄 Licence

MIT - Libre d'utilisation et modification.
