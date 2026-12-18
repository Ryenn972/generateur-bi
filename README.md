# Bon d'intervention

Formulaire web qui rédige le compte-rendu d'une intervention informatique : on coche ce qui a été fait, on valide, puis on copie le texte dans un ticket ou on l'exporte.

Tout tient dans un seul fichier, `index.html`, utilisable sur ordinateur et sur téléphone. Il n'y a rien à installer.

## Fonctionnalités

- Texte rédigé en phrases complètes, accordé selon le nombre de postes, d'utilisateurs et de copieurs
- Éléments non remplis absents du compte-rendu
- Signalement des oublis et des erreurs : adresse IP incorrecte, nom de domaine manquant, postes en double…
- Texte modifiable avant la copie ou l'export
- Export en PDF, XLSX, CSV et TXT

## Utilisation

1. Ouvrir `index.html` dans un navigateur récent, ou l'adresse GitHub Pages du projet.
2. Renseigner le cabinet : nom, date, code à 6 chiffres et nom de domaine. Le code et le domaine ne se saisissent qu'une fois.
3. Indiquer le nombre de postes fixes et portables. Un utilisateur est créé avec chaque poste ; si une personne a deux postes, la sélectionner dans les deux.
4. Remplir les rubriques utiles et laisser les autres vides.
5. Cliquer sur **Valider** pour afficher le compte-rendu.
6. Relire, retoucher si besoin, puis **Copier** ou exporter.

Si le formulaire change après la validation, un message invite à valider de nouveau. Cette action régénère le texte ; le lien **Reprendre ma version retouchée** permet de retrouver les corrections faites à la main.

Le bouton **Nouveau** vide le formulaire et le compte-rendu.

## Rubriques

| Rubrique | Contenu |
| --- | --- |
| Cabinet | Nom, date, code, nom de domaine |
| Postes de travail | Fixes et portables, mise en place, nom `AZ<6 chiffres>-<3 caractères>`, numéro de série, Windows Hello |
| Utilisateurs | Compte Windows, boîtes mail pro et perso, MFA, compte Secib |
| Boîtes mail communes | Adresses, automapping |
| Logiciels installés | Liste à cocher et champ libre |
| Mises à jour effectuées | Windows Update, MS Store, HP Support Assistant, Dell Command Update |
| Copieurs | Marque, modèle, référence, adresse IP, impression, recto verso, pilote, numérisation, postes concernés |
| Réseau | WatchGuard, switchs |
| Détails supplémentaires | Texte libre, repris dans la partie « Observations » |

## Fichiers exportés

Les fichiers sont nommés ainsi :

```
BI_<cabinet>_<code>_<JJ-MM-AAAA>.<extension>
```

Les accents sont retirés du nom du cabinet, et les espaces et caractères spéciaux sont remplacés par des tirets.

## Confidentialité

- Les données saisies restent dans l'onglet : elles ne sont ni envoyées, ni enregistrées, même dans le stockage local du navigateur.
- Fermer ou recharger la page efface la saisie.
- Les fichiers exportés sont enregistrés sur l'appareil et peuvent contenir des données de clients. **Ne pas les déposer dans ce dépôt.**

## Mise en ligne avec GitHub Pages

1. Déposer `index.html` à la racine du dépôt.
2. Dans **Settings → Pages**, choisir **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`.
3. Ouvrir l'adresse affichée. Sur téléphone, elle peut être ajoutée à l'écran d'accueil.

## Personnalisation

Les listes proposées se trouvent dans `index.html`, au début du script, sous le commentaire « Listes à personnaliser » :

| Constante | Contenu |
| --- | --- |
| `LOGICIELS` | Logiciels à cocher |
| `MAJ` | Outils de mise à jour : libellé, puis texte du compte-rendu |
| `MISE_EN_PLACE` | Détails de mise en place : libellé, texte pour un poste, texte pour plusieurs postes |
| `HELLO` | Méthodes Windows Hello : libellé, puis texte du compte-rendu |
| `MFA` | Méthodes MFA |
| `MARQUES` | Marques de copieurs |
| `MAIL_PRO`, `MAIL_PERSO` | Messageries |

Conserver la valeur `Autre` dans les listes qui la contiennent : elle affiche le champ de saisie libre.

## Technique

HTML, CSS et JavaScript, sans bibliothèque externe ni étape de compilation. Les fichiers PDF et XLSX sont générés directement dans le navigateur.
