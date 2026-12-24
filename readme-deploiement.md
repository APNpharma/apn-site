# APN Pharma — site statique

Site vitrine reconstruit à partir de la sauvegarde Odoo (contenu réel) et de la charte APN.
Aucune dépendance serveur : du HTML/CSS statique, déployable partout.

## Structure
```
index.html                      Accueil (toutes les sections)
plaquette.html                  « Découvrir APN Pharma » + lien PDF
liens-utiles.html               Liens utiles
mentions-legales.html           Mentions légales (hébergeur mis à jour : Netlify)
politique-confidentialite.html  RGPD
merci.html                      Page de confirmation du formulaire
assets/                         logos, symbole, favicon, og.png, styles.css, plaquette PDF
_redirects                      redirections 301 des anciennes URL Odoo
netlify.toml                    config Netlify (cache, en-têtes sécurité)
robots.txt, sitemap.xml
```

## Carte du réseau
Liste `PHARMACIES` dans `index.html` (nom, latitude, longitude). 18 officines au 24/12/2026 ; les 8 arrivées en décembre 2026 sont placées au centre de leur commune (à affiner avec l'adresse exacte si besoin).

## Déployer sur Netlify (le plus simple)
1. Allez sur https://app.netlify.com/drop et glissez-déposez le dossier `apnpharma-site`.
   Le site est en ligne en ~20 s sur une adresse `xxxxx.netlify.app`.
   (Pour versionner : poussez le dossier sur un dépôt GitHub et « Import from Git ».)
2. **Domaine** : Site settings → Domain management → Add a domain → `apnpharma.fr`.
3. **DNS chez OVH** (zone DNS du domaine) :
   - Enregistrement **A** `@` → `75.2.60.5`
   - Enregistrement **CNAME** `www` → `<votre-site>.netlify.app.`
   (ou, plus simple, basculer les serveurs DNS OVH vers ceux que Netlify indique.)
4. **HTTPS** : Netlify provisionne le certificat Let's Encrypt automatiquement une fois le DNS propagé.

## Formulaire de contact
Le formulaire utilise **Netlify Forms** (`data-netlify="true"`) : aucune configuration de serveur.
Après le 1er déploiement, les messages arrivent dans Netlify → **Forms**.
Réglez la notification par e-mail vers `contact@apnpharma.fr`
(Forms → Settings → Form notifications).

## À compléter avant la mise en ligne
- [x] **Espace adhérent** : le bouton « Espace adhérent » (en-tête et pied de page) pointe vers le portail https://apn-espace.apnpharma.workers.dev/ ; l'ancienne page `espace-pharmacies.html` y redirige (301, voir `_redirects`).
      Ne fonctionnera que si l'accès Odoo est actif ; à surveiller tant que l'abonnement est expiré.
- [ ] Vérifier le nombre d'officines (10) et de partenaires (22+) affichés sur l'accueil.
- [ ] Optionnel : ajouter un numéro de téléphone (footer / mentions légales).

## Modifier
Tout est éditable dans un éditeur de texte. Les couleurs et polices sont centralisées
en haut de `assets/styles.css` (bloc `:root`). Chaque page partage le même en-tête/pied.

### Modifier un article d'actualité
Les articles sont dans `actualites.html` (page complète) et répétés en aperçu
sur l'accueil `index.html` (section « ACTUALITÉS (aperçu) »).
Chaque article est un bloc HTML repéré par un commentaire `<!-- ARTICLE : … -->`.
Pour en **modifier** un : changez le titre (`<h3>`), la date (`news-meta`),
le texte (`<p>`) et le lien (`href` de la carte).
Pour en **ajouter** un : copiez un bloc `<a class="news-card">…</a>` entier et
collez-le en premier dans `actualites.html` (et, si vous voulez qu'il apparaisse
sur l'accueil, dans la grille d'aperçu de `index.html` — l'accueil n'affiche que
les 3 premiers).

### Mettre une capture d'écran du post LinkedIn
Chaque carte affiche l'image `assets/actu-XXX.jpg`. Pour remplacer le visuel
par une vraie capture du post :
1. Faites une capture d'écran du post LinkedIn (format paysage conseillé, ~16:9).
2. Enregistrez-la dans `assets/` sous le nom déjà référencé par la carte
   (ex. `actu-ag.jpg`, `actu-performance.jpg`…) en écrasant le fichier provisoire.
Si l'image est absente, la carte affiche automatiquement le symbole APN (repli).

### La carte du réseau
La carte est une **carte Leaflet + OpenStreetMap** (plus de Google My Maps, plus
de barre noire). Elle est 100 % autonome : la librairie est embarquée dans
`assets/leaflet/`, seul le fond de carte est chargé en ligne (CARTO, gratuit,
sans clé).
- **Ajouter / modifier une pharmacie** : dans `index.html`, éditez le tableau
  `PHARMACIES` (section « Carte du réseau — Leaflet »). Chaque ligne est
  `["Nom", latitude, longitude]`. Pour trouver les coordonnées : clic droit sur
  le point dans Google Maps → les deux nombres affichés sont lat, lng.
  La carte se recadre automatiquement sur l'ensemble des points (fitBounds).
- **Fond de carte** : Esri « World Light Gray » (gris clair, élégant, sans clé),
  avec repli automatique sur OpenStreetMap si Esri ne répond pas. Aucun compte
  ni clé API requis. Pour un autre rendu, remplacez l'URL `esri` dans le script.
  (Note : CARTO, utilisé au départ, est devenu payant — d'où ce changement.)

### Pages du site
`index.html` (accueil) · `rejoindre-le-groupement.html` · `actualites.html` ·
`plaquette.html` · `liens-utiles.html` ·
`mentions-legales.html` · `politique-confidentialite.html` · `merci.html`.
La page « merci » est en `noindex` (volontairement hors Google). L'Espace adhérent est un site à part, réservé aux pharmacies.
