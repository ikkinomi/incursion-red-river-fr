# FR 0.3.0 bêta — assistant autonome et textes courts

## 0.3.1 bêta — 2 décembre 2026

- Prise en charge du build Steam 27091646.
- Nouveaux libellés du TactiNav et du menu principal.

Pour Incursion Red River 1.4.0.4 / build Steam 26761568.

- Assistant Windows x64 : ouvrir INSTALLER-FR.exe après extraction complète, sans Python à installer.
- Installation manuelle conservée dans le même ZIP ; complément du marché toujours facultatif et inchangé depuis la 0.2.1.
- Contrôle local après mise à jour : build, empreintes et dernier modèle anglais généré, sans correction automatique.
- 35 entrées relues et raccourcies (22 libellés). Noms du jeu, des cartes et des modèles préservés.
- 30 tests du dépôt et 7 tests supplémentaires du préréglage complet passent. Les nouveaux textes et modes partiels restent à essayer en jeu. Aucun nouveau lancement du jeu pour cette version.
- Captures prises dans des dossiers de démonstration : aucun nom Windows ni chemin personnel visible.

[Installation et choix manuel/assistant](https://github.com/ikkinomi/incursion-red-river-fr#installation-ou-mise-à-jour) · [Guide Steam FR](https://steamcommunity.com/sharedfiles/filedetails/?id=3835740541) · [Signaler une erreur](https://github.com/ikkinomi/incursion-red-river-fr/issues/new?template=correction.md)

Fermez le jeu avant modification. Gardez pakchunk99 désactivé. Désactivez le complément du marché après toute mise à jour du jeu jusqu’à nouvelle validation. L’exécutable n’est pas signé numériquement ; aucune certification anticheat revendiquée.

[AZERTY 0.3.0 séparé](https://github.com/ikkinomi/incursion-red-river-fr/releases/tag/azerty-v0.3.0-beta).

# AZERTY 0.3.0 bêta — assistant autonome et groupes de touches

Pour Windows x64 et AZERTY français classique, profil vérifié sur Incursion Red River 1.4.0.4 / UE 5.6.

- Ouvrir AZERTY.exe après extraction complète, avec preset.json à côté. Aucun Python à installer pour la fenêtre.
- Choisir déplacements/actions (4), rangée d’équipement (9), ou les deux (13). Les autres touches et les entrées manette sont conservées.
- Le choix complet reproduit le profil déjà testé en jeu ; les modes partiels sont vérifiés sur copies et restent à essayer en partie.
- Contrôle après mise à jour en lecture seule : profil, conflits et build Steam local.
- Sauvegarde avant modification et restauration contrôlée. Les sources Python et la méthode manuelle restent expliquées.
- Captures de démonstration sans nom Windows ni chemins personnels.

[Fonctionnement et méthodes](https://github.com/ikkinomi/incursion-red-river-fr/tree/main/azerty) · [Guide Steam AZERTY](https://steamcommunity.com/sharedfiles/filedetails/?id=3844936408) · [Signaler un problème](https://github.com/ikkinomi/incursion-red-river-fr/issues/new?template=azerty.md)

Gardez Windows en français pour le terminal. Jeu fermé pour installer/restaurer. Aucun injecteur ou programme résident. Exécutable non signé numériquement ; aucune certification anticheat revendiquée.

[Traduction FR 0.3.0 séparée](https://github.com/ikkinomi/incursion-red-river-fr/releases/tag/v0.3.0-beta).

---

# Traduction FR 0.2.2 bêta — assistant facultatif

Pour Incursion Red River 1.4.0.4 / build Steam 26761568.

- Même traduction et même complément du marché que la 0.2.1, avec ses 240 corrections.
- Un seul ZIP, deux méthodes : copie manuelle sans Python ou assistant graphique facultatif avec Python et Tcl/Tk.
- Détection des bibliothèques Steam, aperçu, sauvegardes et restauration. Le complément du marché reste facultatif et son installation est refusée sur un build non validé.
- Protection des sauvegardes corrigée pour les chemins Windows abrégés (8.3), avec test de régression.
- Glossaire relié au contrôle des traductions, comparaison des nouvelles sources, rapports de longueurs et 28 propositions de libellés courts laissées en relecture.
- J’ai vérifié les fenêtres, l’installation et la restauration sur des copies. 23 tests du dépôt et 7 tests AZERTY supplémentaires passent. Je n’ai pas relancé le jeu pour cette mise à jour des assistants.

[Installation et choix de la méthode](https://github.com/ikkinomi/incursion-red-river-fr#installation-ou-mise-à-jour) · [Guide Steam FR](https://steamcommunity.com/sharedfiles/filedetails/?id=3835740541) · [Signaler un bug ou une erreur](https://github.com/ikkinomi/incursion-red-river-fr/issues/new?template=correction.md)

Le [complément AZERTY 0.2.0](https://github.com/ikkinomi/incursion-red-river-fr/releases/tag/azerty-v0.2.0-beta) est un téléchargement séparé.

Fermez le jeu avant toute modification. Gardez l’ancien pakchunk99 désactivé. Désactivez le complément du marché après une mise à jour du jeu jusqu’à nouvelle validation. Les essais ne couvrent pas toutes les configurations ni tous les écrans.

# AZERTY 0.2.0 bêta — interface et diagnostic

Téléchargement indépendant de la traduction, pour Windows et AZERTY français classique. Profil cible : Incursion Red River 1.4.0.4 / UE 5.6.

- Les 13 touches restent identiques à la 0.1.0 déjà essayée en jeu : ZQSD, A/E, W et la rangée & é " ' ( - è _ ç sans Maj.
- Interface : Vérifier les touches, Installer, Restaurer. Python avec Tcl/Tk nécessaire ; l’ancien mode en console reste disponible.
- Aperçu des touches actuelles, conflits et commandes conservées. Sauvegarde avant modification, restauration contrôlée, profil binaire validé et jeu fermé exigé.
- J’ai testé les fenêtres, les confirmations, l’installation et la restauration sur une copie du profil. L’outil reproduit le profil validé en jeu. Je n’ai pas refait de partie pour cette mise à jour.
- Le guide explique aussi le réglage manuel dans le jeu, avec la limite de la saisie des caractères français non vérifiée dans son menu. Aucune sauvegarde personnelle n’est fournie.

[Fonctionnement et deux méthodes](https://github.com/ikkinomi/incursion-red-river-fr/tree/main/azerty) · [Guide Steam AZERTY](https://steamcommunity.com/sharedfiles/filedetails/?id=3844936408) · [Signaler un problème](https://github.com/ikkinomi/incursion-red-river-fr/issues/new?template=azerty.md)

La [traduction FR 0.2.2](https://github.com/ikkinomi/incursion-red-river-fr/releases/tag/v0.2.2-beta) reste séparée. Gardez Windows en français pour écrire dans le terminal. Pas d’injecteur ni de programme résident ; aucune certification anticheat revendiquée.

---

# Traduction française 0.2.1 bêta

Pour Incursion Red River 1.4.0.4 / build Steam 26761568.

- 240 entrées corrigées : Stock/Crosse selon le contexte, noms AK Star, Longbow, Paraclete Origin et Team Wendy, contrats FANG, terminal et descriptions d’équipement.
- 368 valeurs de la table du marché synchronisées, chemins composés compris ; les dix fichiers des widgets testés restent identiques.
- Glossaire et règles de conservation des noms ajoutés. Contrôles des 6 894 entrées : aucune erreur de structure, variable, balise ou identité ; 667 occurrences de noms protégés vérifiées.
- J’ai installé et testé cette version : elle fonctionne bien sur ma configuration. Cela ne constitue pas un test exhaustif de tous les objets, missions ou transactions.

**Mettre à jour les deux composants**, jeu fermé : `fr/` dans `%LOCALAPPDATA%/Test_C/Saved/Translations`, puis le nouveau `pakchunk98-FrenchMarketTest_P.pak` dans `Test_C/Content/Paks` du jeu. Le nom du .pak est identique, son contenu a changé. Garder l’ancien pakchunk99 désactivé. Désactiver le complément du marché après une mise à jour du jeu jusqu’à nouvelle validation.

Le préréglage AZERTY est un [téléchargement séparé](https://github.com/ikkinomi/incursion-red-river-fr/releases/tag/azerty-v0.1.0-beta), facultatif et indépendant. Il n’est pas inclus dans ce ZIP.

[Installation](https://github.com/ikkinomi/incursion-red-river-fr#installation-ou-mise-à-jour) · [Signaler un bug ou une erreur de traduction](https://github.com/ikkinomi/incursion-red-river-fr/issues/new?template=correction.md)

---

# Mise à jour du patch majeure

**0.2.0 bêta — Incursion Red River 1.4.0.4 / Steam 26761568 — 23 novembre 2026**

- Nouveau complément pour les catégories du marché, les feuilles d’objets, les filtres et les chemins de catégories.
- Traduction JSON de la 0.1.9 incluse, avec les corrections du terminal, de messages radio et de briefings.
- Installation revue : dossier `fr` dans `%LOCALAPPDATA%\Test_C\Saved\Translations`, puis complément `pakchunk98-FrenchMarketTest_P.pak` dans `Test_C/Content/Paks` du jeu.
- L’ancien `pakchunk99-French_P.pak` doit rester désactivé.
- Retour à l’anglais prévu pour un libellé inconnu ; noms propres et identifiants fonctionnels conservés.

**J’ai fait un premier essai concluant. Je referai un test plus approfondi.** Le démarrage, les catégories, un filtre d’objet, sa fiche et la recherche de compatibilité ont été contrôlés. Les achats/ventes, le panier, le marché noir, la saisie dans la recherche, le changement de langue et tous les objets ne sont pas encore validés en jeu. Quelques formulations et textes longs restent à revoir.

**Après une mise à jour du jeu, désactivez le complément du marché jusqu’à nouvelle vérification de compatibilité.** Le dossier de traduction JSON est indépendant.

[Installation complète](https://github.com/ikkinomi/incursion-red-river-fr#installation-ou-mise-à-jour) · [Signaler un bug ou une erreur de traduction](https://github.com/ikkinomi/incursion-red-river-fr/issues/new?template=correction.md)

---

# 0.1.9 bêta — révision du 22 novembre 2026

1092 entrées modifiées ou ajoutées, dont 78 changements limités aux espaces et sauts de ligne. Modèle courant entièrement couvert. Relecture ciblée du terminal, des messages radio, des briefings et des noms propres. Les libellés construits hors localisation restent détaillés dans AUDIT.md.

Contrôles statiques réussis ; validation en jeu de cette révision à effectuer.

Prévue pour Incursion Red River 1.4.0.4, build Steam 26761568. Installation par le dossier `fr` dans `%LOCALAPPDATA%/Test_C/Saved/Translations`, jeu fermé. L’ancien `pakchunk99-French_P.pak` doit rester désactivé.

Certains textes des captures restent en anglais parce qu’ils sont générés hors localisation : inventaire, catégories du marché, titres de commandes, Joinability et RANDOM. Voir l’audit dans l’archive et le dépôt. Cette publication ne prétend pas les corriger.

---

# Version 0.1.8 bêta — jeu 1.4.0.4

**Installation différente des versions précédentes.** Désactivez d’abord `Test_C/Content/Paks/pakchunk99-French_P.pak`, puis copiez le dossier `fr` dans `%LOCALAPPDATA%/Test_C/Saved/Translations`. Choisissez **Français** dans les paramètres du jeu.

La traduction utilise maintenant le format JSON intégré au jeu. Elle comprend 6 773 textes du modèle courant et 96 entrées supplémentaires. Le rapport de chargement indique 0 erreur de formatage et 0 fichier illisible. 50 entrées nouvelles ou modifiées ont été prises en charge. Le lancement, le menu français et un essai en partie ont été confirmés.

25 libellés d’outils ou identifiants internes restent en anglais. Chaque mission et chaque écran restent à vérifier individuellement. Les réglages graphiques du PC de test ont aussi été ajustés après une erreur DirectX de plein écran. La désactivation de l’ancien patch et ce changement ont été appliqués ensemble pour rétablir le lancement.

La procédure complète est dans le README de l’archive et du dépôt.

---

# Version 0.1.7 bêta — compatibilité avec le hotfix 1.4.0.2

Pour **Incursion Red River 1.4.0.2**, build Steam **26596277**.

- 79 entrées nouvelles ou modifiées prises en charge, dont les réglages IA, une réplique de mission, le message de piratage et plusieurs descriptions d’objets.
- Deux libellés d’inventaire « Provisions » traduits par « Vivres ».
- Sept composants de l’inventaire et des missions repris depuis la mise à jour du jeu. Les 86 entrées des quatre cartes ont été vérifiées et les corrections précédentes sont incluses.
- 6 834 entrées compilées et 539 fichiers du patch contrôlés. J’ai vérifié le lancement et l’affichage de la traduction avec cette version.

Jeu fermé, copiez le dossier `Test_C` de l’archive dans le dossier du jeu et remplacez l’ancien fichier `pakchunk99-French_P.pak`. Gardez **English** ou **Français (patch)** comme langue.

## Avertissement au démarrage

Le jeu détecte `pakchunk99-French_P.pak` comme un mod et peut afficher « Mods are installed » en anglais. La fenêtre signale les mods installés et rappelle que des mods conçus pour une version précédente peuvent provoquer un plantage. Si le jeu se lance normalement, fermez la fenêtre pour continuer. Le message peut revenir après une mise à jour du jeu ou un changement de mod.

---

# Version 0.1.6 bêta — nom Discord

Pour **Incursion Red River 1.4.0.1**, build Steam **26487830**.

- Le bouton **Discord** du menu principal conserve le nom du service, au lieu de « Discorde ».
- Correction dans la ressource principale et dans le composant du menu principal.
- Toutes les corrections précédentes sont incluses.

Les 6 756 traductions compilées et leurs empreintes sources ont été vérifiées. Le menu principal a été reconstruit puis relu. Cette correction reste à vérifier visuellement en jeu.

## Installation

**Fermez le jeu avant de remplacer le patch.** Copiez le dossier `Test_C` de l'archive dans le dossier du jeu et remplacez uniquement l'ancien `pakchunk99-French_P.pak`. Gardez **English / Français (patch)** comme langue.

Pour désactiver, jeu fermé, renommez ce fichier en `pakchunk99-French_P.pak.disabled`.

---

# Version 0.1.5 bêta — boîte de munitions vide

Pour **Incursion Red River 1.4.0.1**, build Steam **26487830**.

- Le nom de l'objet **Empty Ammo Can** devient **Boîte de munitions vide**, à la place de « Vider la boîte munitions » : il décrit un objet vide, pas une action.
- Correction dans la ressource principale et dans la table de noms d'objets utilisée par le marchand.
- Les corrections précédentes, dont l'option **Boost** de **Nvidia Reflex**, sont incluses.

Les 6 756 entrées compilées et leurs empreintes sources ont été vérifiées. La table de noms a été reconstruite puis relue. Cette correction reste à vérifier visuellement en jeu.

## Installation

**Fermez le jeu avant de remplacer le patch.** Copiez le dossier `Test_C` de l'archive dans le dossier du jeu et remplacez uniquement l'ancien `pakchunk99-French_P.pak`. Gardez **English / Français (patch)** comme langue. Cette archive comprend les corrections précédentes.

Pour désactiver, jeu fermé, renommez ce fichier en `pakchunk99-French_P.pak.disabled`.

---

# Version 0.1.4 bêta — option NVIDIA Reflex

Pour **Incursion Red River 1.4.0.1**, build Steam **26487830**.

- L'option **Boost** de **Nvidia Reflex** conserve son appellation d'origine. La traduction incorrecte « Coup de pouce » a été supprimée de la ressource de langue et du menu graphique.
- Les corrections de la 0.1.3 sont incluses.

Les 6 756 entrées compilées et leurs empreintes sources ont été vérifiées. Le composant du menu graphique a été reconstruit puis relu. Je n’ai pas encore vérifié cette correction visuellement en jeu ; elle est publiée en bêta.

## Installation

**Fermez le jeu avant de remplacer le patch.** Copiez le dossier `Test_C` de l'archive dans le dossier du jeu et remplacez uniquement l'ancien `pakchunk99-French_P.pak`. Gardez **English / Français (patch)** comme langue. Cette archive comprend les corrections précédentes.

Pour désactiver, jeu fermé, renommez ce fichier en `pakchunk99-French_P.pak.disabled`.

---

# Version 0.1.3 bêta — équipement et dialogues des cartes

Pour **Incursion Red River 1.4.0.1**, build Steam **26487830**.

- Correction des libellés des emplacements d'équipement : casque, porte-plaques, gilet tactique, armes, jumelles, sac à dos et appareil.
- 49 répliques radio supplémentaires traduites manuellement, dont les introductions des cartes.
- 86 entrées ajoutées : dialogues et noms de lieux de Quarry, Delta, Outskirts et Bunker.
- Introduction de Quarry « Quarry is a riverside district… » incluse.
- Libellé du TactiNav raccourci : « Données satellite : OFF » pour l'état non chargé existant. Le fonctionnement du satellite est conservé.
- Corrections précédentes et titre **Incursion Red River** conservés.

Les contrôles des fichiers compilés ont réussi. Je publie cette version en bêta : je n’ai pas encore vérifié toutes les situations en jeu.

## Installation

Jeu fermé, copiez le dossier `Test_C` de l'archive dans le dossier du jeu et remplacez uniquement l'ancien `pakchunk99-French_P.pak`. Gardez **English / Français (patch)** comme langue. L'archive regroupe les corrections précédentes : aucun cumul de versions n'est nécessaire.

Pour désactiver, fermez le jeu et renommez uniquement ce fichier en `pakchunk99-French_P.pak.disabled`.

---

# Version 0.1.2 bêta — inventaire, sous-titres et textes intégrés

Pour **Incursion Red River 1.4.0.1**, build Steam **26487830**.

- Nom du jeu conservé : **Incursion Red River**.
- Traduction des titres et des emplacements de l'inventaire en raid.
- Traduction de l'avertissement sur l'emplacement permanent du TactiNav.
- 25 répliques de voix off relues manuellement et intégrées aux données des missions.
- Reprise de 2 613 champs de texte intégrés aux interfaces et aux missions, dont dix composants du TactiNav.
- Fonctions non concernées conservées à l'identique.
- Correctif des catégories du marchand de la 0.1.1 conservé.

Les fichiers compilés et le contenu de l'archive ont passé les contrôles. Je publie cette version en bêta : je n’ai pas encore vérifié toutes les situations en jeu.

## Installation

Jeu fermé, copiez le dossier `Test_C` de l'archive dans le dossier du jeu et remplacez uniquement l'ancien `pakchunk99-French_P.pak`. Gardez **English / Français (patch)** comme langue. L'archive regroupe les corrections précédentes : aucun cumul de versions n'est nécessaire.

Pour désactiver, fermez le jeu et renommez uniquement ce fichier en `pakchunk99-French_P.pak.disabled`.

---

# Version 0.1.1 bêta — catégories du marchand

Cible : Incursion Red River 1.4.0.1, build Steam 26487830.

- Traduction des catégories du marchand, dont Munitions, Cartouches, Accessoires, Canon, Poignée avant, Conteneurs, Troc et Matériel médical.
- Les catégories étaient affichées depuis des identifiants internes et ne passaient pas par le fichier de langue principal. Le widget lit maintenant une table française dédiée, en conservant les identifiants d'origine.
- Correction de « Sécuriser le marché » en « Marché officiel » dans l'onglet concerné.
- Correction de plusieurs termes d'accessoires dans la ressource de langue.

Les contrôles de compilation et de structure ont réussi. J’ai vérifié la traduction des catégories en jeu.

Installation : jeu fermé, remplacez uniquement l'ancienne archive `pakchunk99-French_P.pak` par celle de cette version. Conservez English / Français (patch) comme langue. Les archives d'origine et les sauvegardes ne sont pas remplacées.

## Version 0.1.0 bêta

Première traduction française pour la version 1.4.0.1 : menus et missions validés en jeu. Certaines catégories du marchand restaient en anglais et sont corrigées dans la version 0.1.1.
