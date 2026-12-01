# Ma petite sirène — application cadeau + espace personnel (PWA)

## Ce que contient l'app
1. **Le cadeau** (s'ouvre le 13 décembre 2026 à minuit, code 1313) : lettre, vœux, 18 coquillages (18 raisons), quiz, cartes à gratter, coffre, gâteau.
2. **Son espace personnel**, utilisable toute l'année :
   - 🏠 Accueil : petit mot du jour, prochains événements, statistiques, raccourcis
   - 🖼️ Galerie privée : import de photos, albums, favoris, visionneuse plein écran
   - 📅 Agenda : calendrier mensuel, événements, anniversaires annuels, rappels
   - 📖 Journal : une page par jour, humeur, série d'écriture, recherche
   - 📚 Lectures : livres à lire / en cours / lus, progression par pages, notes, citations, objectif annuel
   - 🎵 Musique : lecteur avec bibliothèque importée (hors ligne) + playlist offerte
   - 💌 Enveloppes « Ouvre quand… » (depuis l'Accueil) : 6 messages à relire selon l'humeur
   - 🔒 Verrou : elle peut choisir son propre code à 4 chiffres (Accueil > Réglages)
   - 💾 Sauvegarde / restauration en un fichier

## 1. Fichiers (TOUS à la racine du dépôt, aucun dossier)
index.html, style.css, config.js, core.js, story.js, gallery.js, agenda.js, journal.js, reads.js, envelopes.js,
music.js, home.js, app.js, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, icon-maskable-512.png
(Depuis un téléphone, GitHub n'accepte pas les dossiers : c'est pour ça que tout est à plat.)

## 2. Personnaliser (fichier config.js uniquement)
- **from** : ta signature (déjà : "Ton Bel d'amour")
- **since** : date de début de votre histoire (ex. "2025-12-01") pour afficher les jours ensemble
- **letter, wishes, reasons (18 raisons), envelopes, quiz, scratch, chest, finalMessage, dailyMessages** : tous les textes
- Test sans attendre la date : ajoute ?preview à l'adresse (ne jamais l'envoyer à Susudji)

## 3. Mettre en ligne (GitHub Pages, gratuit)
1. Nouveau dépôt public, nom opaque. Add file > Upload files > envoie tous les fichiers ci-dessus > Commit.
2. Settings > Pages > Branch main / dossier / (root) > Save.
3. Lien : https://TON-PSEUDO.github.io/NOM-DU-DEPOT/  (attends 1 à 2 minutes)

## 4. Installer sur SON téléphone (Android / Chrome)
Ouvrir le lien DANS CHROME > bouton « Installer l'application » de l'app, ou menu ⋮ > « Installer l'application ».
Ne pas renommer ni supprimer le dépôt après l'envoi (le lien changerait).

## À savoir (honnêtement)
- Ses photos, son journal, son agenda, ses lectures restent UNIQUEMENT sur son téléphone. Si elle efface les données
  de Chrome ou désinstalle l'app, tout est perdu -> Réglages > Sauvegarder de temps en temps (la musique n'est pas incluse).
- Les rappels d'agenda se déclenchent quand l'app est ouverte ou récemment utilisée.
- Le code 1313 et le verrou personnel sont des barrières de confort ; le contenu du cadeau reste lisible dans les fichiers.
