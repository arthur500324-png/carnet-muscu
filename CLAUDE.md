# Carnet de Muscu

PWA (application web installable) de suivi de musculation **et** de nutrition. Interface en
**français**, pensée **mobile-first** (iPhone), fonctionne **hors-ligne**. Aucune dépendance,
aucun build : tout tient dans des fichiers statiques.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | **Toute l'app** : HTML + CSS (`<style>`) + JS (`<script>`) dans un seul fichier |
| `sw.js` | Service worker — cache hors-ligne (stratégie *cache-first*) |
| `manifest.webmanifest` | Manifeste PWA (nom, couleurs, icônes, `display: standalone`) |
| `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` | Icônes (PNG requis pour l'écran d'accueil iOS via `apple-touch-icon`) |

Dépendances chargées **au runtime** (donc internet requis pour ces fonctions uniquement) :
- **barcode-detector** (ZXing WebAssembly, CDN jsDelivr) — chargé à la demande au 1er scan de code-barres.
- **Open Food Facts** (API publique) — recherche produit + lecture code-barres.

## Données (localStorage)

Helper `DB` (`load`/`save`), toutes les clés sont préfixées `muscu_`. Sauvegarde via `persist()`.

| Clé | Contenu |
|---|---|
| `exercises` | `[{id, name, group}]` — bibliothèque d'exercices |
| `sessions` | séances terminées `[{id, date, items:[{exerciseId, sets:[{weight,reps,done}]}]}]` |
| `draft` | séance en cours (même forme, items ont aussi `target:{sets,reps}`) |
| `nutriLog` | `{ "YYYY-MM-DD": [{id,name,brand,barcode,img,kcal100,p100,c100,f100,grams}] }` |
| `nutriGoals` | `{kcal,p,c,f}` objectifs quotidiens |
| `meals` | repas réutilisables `[{id,name,items:[{name,brand,barcode,img,kcal100,p100,c100,f100,grams}]}]` |
| `favs` | aliments favoris `[{name,brand,barcode,img,kcal100,p100,c100,f100}]` |
| `profile` | `{sex,birth,height,act,eq,obs,goal,surplus}` — profil ; `obs` = maintien corrigé (kcal) ou `null` |
| `weights` | `{ "YYYY-MM-DD": kg }` pesées |
| `progressSel`, `progMetric` | sélection de l'onglet Progrès |

> Les données vivent **sur l'appareil**. Une mise à jour du code **ne les efface pas**.
> Sauvegarde/restauration via **Historique → Exporter / Importer** (`exportData` / `importData`).

## Architecture JS (dans `index.html`)

- 5 onglets : `today` (Séance), `history`, `nutrition`, `exos` (Exercices), `progress`.
- Routeur `render()` → `renderToday` / `renderHistory` / `renderNutrition` / `renderExos` / `renderProgress`.
- Système de modale unique (`openModal`/`closeModal`, `#sheet`) pour tous les formulaires.
- `uid()` pour les ids, `epley(w,r)` pour le 1RM estimé.

### Programme hebdo
Constante `PROGRAM` indexée par jour (`getDay()`, 0=dim … 6=sam) :
- **Lundi (1) = Jeudi (4)** : PEC · Dos · Épaules
- **Mardi (2) = Vendredi (5)** : Bras · Jambes
- (jeudi/vendredi réutilisent le même objet que lundi/mardi)

`resolveProgram()` relie chaque item du programme à un exercice **par son nom** (le crée s'il
manque). À rappeler après un import de sauvegarde pour re-lier le programme aux exercices importés.

### Fonctions notables
- `startDaySession(dow)` — démarre une séance pré-remplie (séries + objectif de reps).
- `lastPerf` / `suggestion` — dernière perf d'un exo + suggestion de charge.
- Comparaison **série par série** dans la séance en cours (« Semaine passée : … ✅ battu »).
- Onglet Progrès : graphique commutable **1RM estimé / Charge max / Volume** (`drawChart`).
- Nutrition : anneaux de progression SVG (`ringEl`, `macroRing`), scan (`openScanner`/`onScanned`/
  `fetchBarcode`), recherche (`runSearch`/`normalizeProduct`), repas, objectifs.
- Maintien et macros : `maintInfo` (Ten Haaf / Mifflin / Harris-Benedict × activité), `macrosFor` (macros par objectif),
  `estimateMaint` (correction d'après pesées + repas notés), `openGoals`/`openProfile`/`openWeight`/`openAdjust`.

## ⚠️ Conventions à respecter

1. **À CHAQUE modif de l'app, incrémenter `CACHE` dans `sw.js`** (`carnet-muscu-vN`).
   Sans ça, le service worker continue de servir l'ancienne version en cache. *(actuel : v14)*
2. **Chemins relatifs uniquement** (l'app est servie sous un sous-chemin GitHub Pages
   `/carnet-muscu/`). Pas de chemins absolus commençant par `/`.
3. **UI en français**, ton tutoiement, style cohérent avec l'existant (variables CSS `--accent`, etc.).
4. Ajouter tout nouvel asset à la liste `ASSETS` de `sw.js` pour le hors-ligne.

## Hébergement & mises à jour

- **GitHub Pages**, dépôt `arthur500324-png/carnet-muscu`, branche `main` (root).
- URL : **https://arthur500324-png.github.io/carnet-muscu/**
- Mise à jour : uploader les fichiers modifiés sur GitHub (navigateur : *Add file → Upload files*),
  ~1 min de build, puis fermer/rouvrir l'app sur l'iPhone.
- Le **scan caméra** ne fonctionne qu'en **HTTPS** (donc OK sur GitHub Pages, KO en `file://`).

## Tester en local

Serveur statique au choix, p. ex. `python -m http.server 4321` puis ouvrir `http://localhost:4321`
(localhost est un contexte sécurisé : la caméra y est autorisée). Le service worker met en cache
agressivement — en dev, désinscrire le SW + vider les caches après chaque changement.
