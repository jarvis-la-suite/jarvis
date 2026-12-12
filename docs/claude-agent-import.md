# Importer des agents Claude

## Sources disponibles

- **Claude Code** : les fichiers `~/.claude/agents/*.md` et `.claude/agents/*.md` dans un projet sont des sous-agents locaux. Leur frontmatter peut contenir `name`, `description`, `tools` et `model`, suivi de la consigne.
- **Projets claude.ai** : l'export de données contient un `projects.json` avec les noms, descriptions, instructions et documents de connaissance des projets. Le format n'est pas documenté et devra être vérifié avec un export réel.
- **Claude Desktop** : ses projets ne sont pas stockés localement ; ils suivent le parcours d'export claude.ai.

Il n'y a pas d'API publique pour lister les projets claude.ai. Jarvis ne doit pas se connecter à la session du navigateur ni demander les identifiants Claude. Une synchronisation automatique n'est donc pas proposée.

## Parcours proposé

Dans Accueil > Agents > **Ajouter un agent**, proposer deux choix : **Depuis un fichier d'agent Claude Code** et **Depuis un export Claude**.

Pour Claude Code, l'utilisateur choisit un ou plusieurs fichiers `.md`. Jarvis préremplit le nom, la description et la consigne depuis les champs reconnus et présente un aperçu éditable avant enregistrement. Les permissions `tools` et le modèle Claude sont informatifs : ils ne sont pas importés comme permissions Jarvis. Les outils Jarvis restent à choisir dans la fiche de l'agent et sont plafonnés par les réglages généraux.

Pour claude.ai, l'utilisateur choisit son fichier d'export, sélectionne les projets à importer, puis confirme les agents proposés. Nom, description et instructions sont repris ; les agents restent modifiables avant leur création. L'import est local : aucun fichier n'est envoyé à un service tiers.

Un fichier invalide, un projet sans instructions ou une entrée déjà importée doit être signalé dans la liste sans interrompre les autres imports. Les erreurs indiquent le nom de fichier ou du projet, sans recopier son contenu.

## Limites et décisions à confirmer

- Le format réel de `projects.json` doit être contrôlé sur un export claude.ai récent avant de figer le parseur.
- Les documents de connaissance d'un projet peuvent devenir des savoir-faire Jarvis rattachés à l'agent ; il faut confirmer si l'import doit les inclure et comment les présenter avant de coder cette partie.
- Le parcours ci-dessus suppose que plusieurs fichiers Claude Code peuvent être sélectionnés en une fois. L'alternative est un import d'un dossier complet, ce qui demande de parcourir les répertoires locaux côté serveur.
- Les modèles épinglés et outils Claude n'ont pas d'équivalent fiable dans Jarvis : ils ne sont pas transférés.

## Découpage d'implémentation proposé

1. Import Claude Code depuis des fichiers `.md` choisis par l'utilisateur, avec aperçu, validation et création via les routes d'agents existantes.
2. Import des projets depuis `projects.json` choisi dans l'export, après validation du format avec un export réel.
3. Import des documents de connaissance comme savoir-faire uniquement après décision sur leur traitement.

L'interface ajoute les nouvelles chaînes dans les fichiers i18n et une astuce d'accueil traduite. Aucun accès réseau à Claude n'est nécessaire.
