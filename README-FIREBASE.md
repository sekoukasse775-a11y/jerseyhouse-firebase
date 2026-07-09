# Migration Supabase → Firebase — Guide de déploiement

Le code a été migré. Il ne me reste que 4 choses que **vous seul** pouvez faire
(je n'ai pas accès à votre compte Google/Firebase ni à votre projet Vercel) :
créer le projet Firebase, activer Firestore + Auth, créer votre compte admin,
et coller les clés dans Vercel.

Comptez 10-15 minutes.

## 1. Créer le projet Firebase

1. Allez sur https://console.firebase.google.com
2. **Ajouter un projet** → nommez-le (ex: `jersey-house`) → suivez l'assistant
   (vous pouvez désactiver Google Analytics, pas nécessaire ici)
3. Une fois créé, cliquez sur l'icône **Web `</>`** pour ajouter une app web
   → nommez-la (ex: `jersey-house-web`) → **Enregistrer l'app**
4. Firebase affiche un objet `firebaseConfig` avec 6 valeurs
   (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`)
   → gardez cette page ouverte, vous en aurez besoin à l'étape 4

## 2. Activer Firestore

1. Menu de gauche → **Build → Firestore Database** → **Créer une base de données**
2. Choisissez une région proche de vos utilisateurs (ex: `eur3` Europe)
3. Mode : commencez en **mode production** (on règle les permissions ensuite)
4. Une fois créée, onglet **Règles** → remplacez le contenu par :

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /state/{docId} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

Ça veut dire : tout le monde peut **lire** le catalogue (page d'accueil publique),
mais seul un utilisateur **connecté** (votre compte admin) peut **écrire**
(ajouter/modifier un maillot). Cliquez **Publier**.

## 3. Activer Authentication et créer votre compte admin

1. Menu de gauche → **Build → Authentication** → **Get started**
2. Onglet **Sign-in method** → activez **E-mail/Mot de passe**
3. Onglet **Users** → **Add user** :
   - Email : `admin@jerseyhouse.ml`
   - Mot de passe : `Admin2024`
   (ou tout autre email/mot de passe de votre choix — c'est celui-ci que vous
   utiliserez ensuite pour vous connecter sur `/admin-login` du site)

## 4. Ajouter les clés dans Vercel

1. Dans Firebase (page gardée ouverte à l'étape 1), copiez les 6 valeurs
2. Sur https://vercel.com → votre projet → **Settings → Environment Variables**,
   ajoutez ces 6 variables (Production **et** Preview **et** Development) :

| Nom Vercel                          | Valeur Firebase          |
|--------------------------------------|---------------------------|
| `VITE_FIREBASE_API_KEY`              | `apiKey`                  |
| `VITE_FIREBASE_AUTH_DOMAIN`          | `authDomain`               |
| `VITE_FIREBASE_PROJECT_ID`           | `projectId`                |
| `VITE_FIREBASE_STORAGE_BUCKET`       | `storageBucket`            |
| `VITE_FIREBASE_MESSAGING_SENDER_ID`  | `messagingSenderId`        |
| `VITE_FIREBASE_APP_ID`               | `appId`                    |

3. **Redéployez** le projet (Vercel → Deployments → ⋯ → Redeploy) pour que les
   nouvelles variables soient prises en compte.

## 5. (Dev local uniquement)

Si vous travaillez en local : copiez `.env.example` en `.env` et remplissez
les mêmes 6 valeurs, puis `pnpm install` (installe le nouveau package
`firebase`) et `pnpm dev`.

## Ce qui a changé dans le code

- `src/lib/firebase.ts` (nouveau) : initialise Firebase à partir des variables d'environnement.
- `src/app/App.tsx` : les appels vers l'ancien backend Supabase ont été
  remplacés par Firestore. Les produits/commandes/clients sont stockés dans
  3 documents (`state/products`, `state/orders`, `state/customers`) et
  **synchronisés en temps réel** (`onSnapshot`) — un ajout de maillot par
  l'admin apparaît instantanément sur toutes les pages ouvertes, et reste
  après un refresh.
- La connexion admin (`/admin-login`) utilise désormais **Firebase
  Authentication** au lieu d'un mot de passe codé en dur — c'est ce qui
  sécurise l'écriture selon les règles Firestore ci-dessus.
- L'ancien dossier `supabase/` et `utils/supabase/` ont été supprimés.

## Vérifier que ça marche

1. Une fois déployé, ouvrez le site → allez sur `/admin-login` (ou le bouton
   Admin) → connectez-vous avec l'email/mot de passe créé à l'étape 3.
2. Ajoutez un maillot dans **Produits**.
3. Ouvrez la page d'accueil dans un **autre onglet** (ou après un refresh) :
   le maillot doit apparaître, avant même de recharger.
4. Dans Firebase Console → Firestore Database → Data, vous devriez voir la
   collection `state` avec les documents `products`, `orders`, `customers`.
