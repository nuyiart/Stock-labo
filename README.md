# 👓 STOCK VERRES LPT (v2)

**Stock Verres LPT** est une application web autonome (PWA *Single-File*) conçue spécifiquement pour les opticiens en magasin **Lunettes Pour Tous**. Elle permet de gérer rapidement l'inventaire des verres unifocaux en tiroir et de générer instantanément des bons de commande de réapprovisionnement.

---

## 🚀 Fonctionnalités Principales

### 📥 1. Vue Matrice (Saisie Tiroir Réactive)
* **Grille Dioptrique Complète** : Plage unifocale standard allant des sphères **+8.00 à -8.00** aux cylindres **+4.00 à 0.00** (par pas de 0.25 D).
* **Contrôles Raccourcis ultra-rapides** :
  * **Clic gauche simple** : Ajoute **+1** au stock de la case.
  * **Clic droit** : Retire **-1** au stock de la case (menu contextuel désactivé).
  * **Double-clic** : Ouvre une boîte de saisie pour entrer directement la quantité exacte souhaitée.
* **Indicateurs de Statut Visuels** :
  * 🔴 **Rouge** : Rupture stricte (`Stock = 0`).
  * 🟡 **Jaune** : Stock critique (`Stock < Seuil de réapprovisionnement`).
  * 🟢 **Vert** : Stock suffisant (`Stock >= Seuil`).
* **Filtres de Navigation** :
  * Sélecteur parmi **14 traitements LPT** (Suprême, Digital Protect, Premium, Basic, Clariteens, Solaires, Polarisés, Solarisation).
  * Filtrage rapide par type de puissance : *Toutes, Positives (+), Négatives (-) ou Plan (0.00)*.
  * Ajustement dynamique du seuil de réapprovisionnement (par défaut à 2 unités).

---

### 🛒 2. Tableau des Verres Manquants (Bon de Commande)
* **Filtrage Automatique** : Masque les verres disponibles pour se concentrer uniquement sur les références à commander (`Stock < Seuil`).
* **Calcul Automatique des Quantités** : Détermine la quantité exacte à commander pour revenir au seuil minimal configuré.
* **Filtres & Recherche** : Recherche instantanée par dioptrie (+2.00, -1.25, etc.) ou statut (Rupture / Critique).
* **Réapprovisionnement Unitaire** : Bouton d'action directe pour réintégrer les verres reçus (+1).

---

### 💾 3. Export & Sauvegarde
* **Export CSV** : Génération en un clic du bon de commande au format CSV (compatible Excel, OpenOffice et systèmes internes LPT) encodé en UTF-8 avec BOM.
* **Sauvegarde Locale en Temps Réel** : Stockage automatique via `localStorage`. Les données sont conservées même après fermeture du navigateur ou redémarrage de l'appareil.
* **Réinitialisation Sécurisée** : Bouton de remise à zéro du stock complet protégé par une confirmation.

---

### 📱 4. Application Web Mobile & Tablette (PWA)
* **Mode Standalone** : S'installe directement sur l'écran d'accueil des tablettes et smartphones du magasin sans barre de navigation.
* **Fonctionnement Hors-Ligne** : Intégration d'un *Service Worker* permettant d'utiliser l'application même en cas de coupure du réseau Wi-Fi magasin.

---

## 🛠️ Stack Technique

* **Format** : Single-file HTML5 / JavaScript Vanilla (ES6+)
* **Styles & UI** : [Tailwind CSS CDN](https://tailwindcss.com/) + Charte graphique Lunettes Pour Tous (`#04A6ED` / `#0B132B`)
* **Iconographie** : [FontAwesome 6.5.1](https://fontawesome.com/)
* **Typography** : Google Fonts (*Montserrat* & *Inter*)
* **Persistance** : HTML5 `localStorage`

---

## 📦 Installation & Utilisation

1. **Lancement Direct** : Ouvrez le fichier `stock_verres_lpt-v2.html` dans n'importe quel navigateur web récent (Chrome, Safari, Edge, Firefox). Aucune installation de serveur n'est requise.
2. **Installation sur Tablette / Écran d'accueil** :
   * **Sur Android / Chrome** : Cliquez sur le bandeau d'installation supérieur ou utilisez le menu du navigateur $\rightarrow$ *Installer l'application*.
   * **Sur iPad / Safari** : Appuyez sur l'icône de partage $\rightarrow$ *Sur l'écran d'accueil*.

---

## 📋 Structure du Fichier

```text
stock_verres_lpt-v2.html
├── Banner PWA & Meta Tags (Icones Data-URI / Manifest JSON)
├── Header & Charte LPT (KPIs & Métriques globales)
├── Vue Matrice (Grille Tiroir interactive)
├── Vue Liste (Tableau des manquants & Bon de commande)
└── Script JS (Logique métier, événements de clic, persistance & export CSV)
