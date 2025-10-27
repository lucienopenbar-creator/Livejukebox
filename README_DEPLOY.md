# 🚀 Déploiement sur Render (frontend + backend séparés)

## 1️⃣ Préparer ton dépôt
1. Crée un dépôt GitHub (ex: `jukebox-live`)
2. Envoie tout le contenu du dossier `jukebox-proto` sur ce repo.

## 2️⃣ Déploiement Backend
1. Connecte-toi à [https://render.com](https://render.com)
2. Clique sur **"New +" → Web Service**
3. Choisis ton repo GitHub
4. Sélectionne **"Use existing Render YAML"**
5. Choisis `render-backend.yaml`
6. Laisse le plan **Free**, puis clique sur **Deploy Web Service**
7. Quand c’est terminé, note l’URL (ex: `https://jukebox-backend.onrender.com`)

## 3️⃣ Déploiement Frontend
1. Retourne sur Render → **"New +" → Static Site**
2. Choisis ton repo GitHub
3. Sélectionne **"Use existing Render YAML"**
4. Choisis `render-frontend.yaml`
5. Dans les variables d’environnement, ajoute :
   - `VITE_BACKEND_URL` = l’URL du backend Render que tu viens d’obtenir
6. Clique **Deploy Static Site**

## 4️⃣ Mise à jour
- Chaque fois que tu pousses sur GitHub (`git push`), Render redéploie automatiquement.
- Tu peux vérifier les logs dans l’onglet **Events**.

## 5️⃣ QR Code
Une fois le frontend en ligne (ex: `https://jukebox-frontend.onrender.com`),
demande à ChatGPT de régénérer un QR code vers cette URL :
> “Génère un QR code vers https://jukebox-frontend.onrender.com”

Et imprime-le pour ton public 🎶
