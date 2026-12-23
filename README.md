
<p align="center">
  <a href="https://v2.tauri.app"><img src="src-tauri/icons/128x128@2x.png" width="110" height="110" alt="Tauri" align="middle" /></a>
  &nbsp;&nbsp;<img src="plus.svg" width="64" height="64" alt="+" align="middle" />&nbsp;&nbsp;
  <a href="https://bcat.website"><img src="https://www.bcat.website/assets/catalyst-logo-X1GLchXv.png" width="110" height="110" alt="Catalyst" align="middle" /></a>
</p>
<h1 align="center">Catalyst — Modèle Multiplateforme Tauri v2</h1>

<p align="center">
  Modèle de départ minimaliste pour <strong><a href="https://bcat.website">Catalyst</a></strong>, conçu avec <a href="https://tauri.app">Tauri v2</a> et <strong>Rust</strong> pour compiler des applications de bureau, mobiles et web depuis un seul dépôt.
</p>

---

## Architecture et répartition des rôles

Tauri utilise le moteur de rendu web natif de chaque système d'exploitation (WebView2 sous Windows, WebKit sous macOS/Linux/iOS, Android System WebView) piloté par un cœur Rust :

| Composant | Rôle dans le projet |
| :--- | :--- |
| **Frontend (`src/`)** | Interface utilisateur web (HTML, CSS, TypeScript / Vite) |
| **Backend (`src-tauri/`)** | Logique système native, accès fichiers et fenêtres en Rust |
| **Catalyst** | Détection du projet, compilation cloud multiplateforme et gestion des artefacts |

---

## Démarrage rapide en local

### Prérequis
- **Rust et Cargo** (installés via `rustup`)
- **Node.js** (version LTS) et votre gestionnaire de paquets (`npm`, `yarn` ou `pnpm`)
- **Dépendances système** propres à votre OS (WebView2 sous Windows, Xcode sous macOS, ou WebKitGTK sous Linux)

### Installation et lancement

1. Cliquez sur **Use this template** > **Create a new repository** sur GitHub, puis clonez votre dépôt :

   ```bash
   git clone https://github.com
   cd VOTRE-DEPOT
   ```

2. Installez les dépendances JavaScript et lancez l'aperçu local :

   ```bash
   npm install
   npm run tauri dev
   ```

---

## Structure du projet

```text
├── src/                        # Code source de l'interface web (Frontend)
│   └── main.ts                 # Point d'entrée de l'interface
├── src-tauri/                  # Code source natif Rust (Backend)
│   ├── capabilities/           # Permissions et droits accordés au frontend
│   │   └── default.json        # Permissions par défaut
│   ├── icons/                  # Icônes de l'application (PNG, ICNS, ICO)
│   ├── src/
│   │   ├── lib.rs              # Commandes Tauri exposées au JavaScript
│   │   └── main.rs             # Point d'entrée de l'exécutable
│   ├── build.rs                # Script de compilation Tauri
│   ├── Cargo.toml              # Dépendances et métadonnées Rust
│   └── tauri.conf.json         # Configuration principale (identifiant, fenêtres, bundle)
├── index.html                  # Page HTML racine
└── package.json                # Dépendances et scripts Node.js
```

---

## Communication Frontend ↔ Rust (Commandes IPC)

Dans **Tauri v2**, les fonctions Rust marquées avec `#[tauri::command]` dans `src-tauri/src/lib.rs` s'appellent directement depuis votre code TypeScript via `invoke` :

```rust
// src-tauri/src/lib.rs
#[tauri::command]
fn saluer(nom: &str) -> String {
    format!("Bonjour, {} !", nom)
}
```

```ts
// src/main.ts
import { invoke } from '@tauri-apps/api/core';

const message = await invoke<string>('saluer', { nom: 'Catalyst' });
```

---

## Builds Tauri et de bureau avec Catalyst

### 1. Préparer le projet
- **Fichiers et configuration :** Vérifiez `src-tauri/tauri.conf.json`, les dépendances du frontend (`package.json` et lockfile), les fichiers Rust (`Cargo.toml`, `Cargo.lock`), les icônes (`src-tauri/icons/`) ainsi que les paramètres d'identité du produit (`identifier`, ex. `website.bcat.monapp`).
- **Build web fonctionnel :** Le build web doit fonctionner sans erreur avant l'empaquetage natif.
- **Compatibilité mobile :** Les cibles mobiles (`android`, `ios`) nécessitent **Tauri 2** ; vérifiez la compatibilité des plugins natifs employés.

### 2. Cibles et exemples de formats gérés
Depuis l’application [Catalyst](https://bcat.website), importez votre dépôt et choisissez la cible **Desktop (Tauri)** (Windows est proposé par défaut pour les projets de bureau) :

| Cible | Exemples de formats gérés |
| :--- | :--- |
| **Windows** | `.msi`, `.exe` |
| **Linux** | `.deb`, `.AppImage`, `.rpm` |
| **macOS** | `.dmg`, `.app` |
| **Android** | `.apk`, `.aab` (Tauri 2 requis) |
| **iOS** | `.ipa` (Tauri 2 requis) |
| **Web** | Bundle statique du frontend |

*(Cette liste décrit des formats gérés par Catalyst ; les formats effectivement produits dépendent du système ciblé et de la configuration du pipeline).*

### 3. Vérification et exécution via Catalyst CLI
Sélectionnez explicitement le système cible (`windows`, `linux` ou `macos`) :

```bash
catalyst check . --target windows
catalyst run . --mode actions --target windows
```

- Remplacez `windows` par `linux` ou `macos` selon la cible visée.
- Les builds natifs peuvent dépendre d'un runner et d'outils propres à la plateforme ; conservez toujours le mode prévu par le workflow du projet.

### 4. Signature, artefacts et vérification d'installation
- **Signature et notarisation :** Les installateurs non signés peuvent déclencher des avertissements de sécurité. Pour distribuer l'application, configurez la signature et la notarisation requises par votre plateforme et votre public.
- **Sécurité des secrets :** Les certificats et mots de passe ne doivent **jamais** être inclus dans le dépôt Git.
- **Contrôle de l'artefact :** Récupérez l'artefact depuis la page du build ou la section **Artefacts** du projet (un format `.app` peut être livré dans une archive ou une image disque selon la configuration), vérifiez son empreinte **SHA-256** et testez son installation sur un système propre.

---

## Dépannage

| Symptôme | Cause probable et vérification |
| :--- | :--- |
| **Échec de compilation ou d'empaquetage** | Consultez les journaux et l'identifiant de build dans Catalyst, et vérifiez que le build web passe localement. |
| **Erreur de permission API** | Vérifiez que le plugin ou la commande est autorisé dans `src-tauri/capabilities/default.json`. |
| **Échec de compilation Cargo** | Contrôlez la compatibilité des crates dans `src-tauri/Cargo.toml` et versionnez `Cargo.lock`. |
| **Écran blanc au démarrage** | Vérifiez `build.frontendDist` et `build.devUrl` dans `src-tauri/tauri.conf.json`. |

---

## Ressources

- **Plateforme Catalyst :** https://bcat.website
- **Guides Catalyst (Builds Tauri & Builds de bureau) :** https://bcat.website

