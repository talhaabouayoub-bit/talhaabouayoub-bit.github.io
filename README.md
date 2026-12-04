# Mes applis

Page d’accueil : liens, bouton Envoyer et QR code de chaque appli. Ajouter une appli = une ligne dans `APPS` (index.html).

Pas de service worker ici exprès : un service worker à la racine prendrait la main sur les autres applis du site.

`lib/qrcode.js` : qrcode-generator 2.0.4 (Kazuhiko Arase, licence MIT).
