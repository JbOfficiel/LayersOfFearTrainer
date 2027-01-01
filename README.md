# Layers of Fear (2023) — Trainer v1.0.1

Trainer solo externe pour **Layers of Fear (2023)** (Steam 1946700, Unreal Engine 5.2.1).
Un seul exécutable : `dist\LayersOfFearTrainer.exe`. Aucun fichier à importer, aucune installation de Cheat Engine.

## Utilisation

1. Lancez le jeu (ou le trainer d'abord : il détecte le jeu automatiquement).
2. Activez les cheats avec les interrupteurs ou les raccourcis (modifiables dans l'interface).
3. L'indicateur de connexion, l'histoire en cours et l'état réel de chaque cheat sont affichés en permanence.

| Raccourci | Cheat |
|---|---|
| Num 1 | Invincibilité |
| Num 2 | Ennemis figés |
| Num 3 | Lanterne illimitée |
| Num 4 | Lampe torche illimitée |
| Num 5 | Immunité au délire |
| Num . | Tout désactiver |

## Fonctionnement (mécanismes réels du jeu)

Tout est résolu **au lancement, dans le processus du jeu** : réflexion Unreal (GNames et GObjects trouvés par signature) et signatures d'instructions vérifiées par recoupement. Aucune adresse n'est codée en dur. Si une signature ne correspond plus (mise à jour du jeu), le cheat concerné se marque « indisponible » au lieu d'écrire au hasard.

| Cheat | Mécanisme | Histoires |
|---|---|---|
| Invincibilité | Variable du jeu `lof.debug.WifeAttackEnabled` mise à 0 : c'est le premier test de l'attaque mortelle de l'Épouse, et l'attaque du délire en hérite. Dans l'histoire de l'Acteur, le drapeau d'immortalité natif du `LOF2CharacterHealthComponent` est en plus maintenu (les dégâts non forcés sont refusés par le jeu lui-même). La mort scriptée hors des limites de la carte reste active pour éviter tout blocage. | Toutes |
| Ennemis figés | Dilatation temporelle propre à l'acteur (`CustomTimeDilation`) quasi nulle, appliquée à l'Épouse (`LWifeEnemy`) et à Mai (`LOF2MaiCharacter`) **actifs**, et à leur contrôleur. Les ennemis ne disparaissent pas. Le cheat se relâche automatiquement pendant les séquences scriptées pour ne pas bloquer l'histoire. | Partout où l'Épouse ou Mai sont actives |
| Lanterne illimitée | Jauge `FuelAlpha` du `LightGun` remise à plein, et la variable du jeu `lof.debug.LightGunFuelConsumptionEnabled` coupée quand toutes les lumières présentes sont couvertes. Plus de surchauffe, donc plus d'extinction forcée. | Histoires avec lanterne (Peintre, Épouse) — la lampe de l'Écrivain n'a pas de limite dans le jeu |
| Lampe torche illimitée | Même mécanisme, appliqué aux lampes torches (`bp_LightGun_Daughter_C`, `LOF2LightGun`). | Fille, Acteur |
| Immunité au délire | Le niveau du `LDeliriumManagerComponent` est ramené à son plancher : l'attaque de délire ne se déclenche jamais. | Épouse |

Quand un cheat est désactivé, les valeurs d'origine sont restaurées : variables du jeu, drapeau d'immortalité et dilatation temporelle. Le carburant et le délire ne sont pas « rendus » : la jauge est simplement laissée au niveau atteint et le jeu reprend sa logique normale.

### Notes sur le cahier des charges

- **« Objets maudits »** : le code du jeu ne contient aucun mécanisme portant ce nom ou infligeant des dégâts par contact d'objet. Le seul danger mortel lié à l'environnement est la **jauge de délire**. Le cheat correspondant s'appelle donc honnêtement « Immunité au délire » plutôt qu'un cheat fictif.
- **Mannequins** (mini-jeu de l'Acteur) : ils ne sont pas mortels dans le code. Ils sont laissés intacts.
- **Mode sûr officiel** : le jeu a un `bSafeMode` qui modifie le calcul des fins. Le trainer **ne l'utilise pas** pour ne pas altérer la progression.
- Aucun script de progression n'est modifié : pas de patch de bytecode, pas de suppression d'acteur, pas de saut de séquence.

## État de vérification (honnête)

- ✅ Résolution des 5 sites natifs sur la build Steam 16329825 (SHA-256 `65b6f721…767b`), recoupée avec le désassemblage.
- ✅ Écriture puis restauration des variables du jeu vérifiées sur le processus réel (test automatisé : 1 → 0 → 1).
- ✅ **Effets en jeu** : confirmés par le retour d'un joueur qui a terminé le jeu. Il s'agit d'un retour global, pas d'un test chronométré cheat par cheat. L'interface affiche « VÉRIFIÉ EN JEU » dans les histoires où chaque mécanique existe. Merci de signaler tout problème.

## Mises à jour automatiques

- Le trainer vérifie un manifeste au démarrage, puis toutes les 30 minutes.
- Le manifeste est signé ECDSA P-256 et le fichier est contrôlé par SHA-256.
- Remplacement de l'EXE avec contrôle de santé et retour arrière automatique en cas d'échec.
- Canal par défaut : `https://github.com/JbOfficiel/LayersOfFearTrainer/releases/latest/download/update.json` (modifiable dans les paramètres).
- Publier une version : `tools\ReleaseTool` signe `update.json` avec la clé privée stockée dans `%APPDATA%\LayersOfFearTrainer-Release\keys\`. **Ne jamais partager cette clé.**

## Plantages du jeu

Les plantages observés pendant le développement sont des `GPUCrash` : « Streamline/DLSSG present failed ». Ils viennent de la **génération d'images DLSS (Frame Generation)**, y compris sans trainer lancé. Si le jeu se ferme subitement, désactivez la Frame Generation dans les options graphiques.

## Fichiers

- Paramètres et journal : `%APPDATA%\LayersOfFearTrainer\` (`trainer.log`).
- Sources : `src\Trainer.Core` (moteur, cheats) et `src\LayersOfFearTrainer` (interface WPF).
- Outils d'analyse : `tools\UEDump`, `tools\*.py`.
- Rebuild : `dotnet publish src\LayersOfFearTrainer -c Release -o dist`.
