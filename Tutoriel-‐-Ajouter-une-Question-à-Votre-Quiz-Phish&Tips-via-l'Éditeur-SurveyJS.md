Ce tutoriel vous guide pour modifier un quiz existant et y ajouter une nouvelle question, ainsi qu'une question de type *expression* pour afficher le détail de la réponse. Il vous permettra également de créer un nouveau quiz, si besoin.

---

## Étapes à Suivre

### 1. Accéder à l'Éditeur

- Cliquez sur le lien ci-après : https://surveyjs.io/create-free-survey pour accéder à l'éditeur en ligne SurveyJS.

---

### 2. Copier le Fichier JSON du Quiz

- Une fois dans l'éditeur, ouvrez l'onglet **JSON Editor**.
- **Copiez le contenu JSON** du quiz que vous souhaitez modifier afin d'avoir un quiz entièrement éditable.

---

### 3. Ajouter une Nouvelle Question

- **Identifiez la dernière question** du quiz.  
  Par exemple, si la dernière question porte le nom `("Question name")` `"question6"`, la nouvelle question devra être nommée `"question7"`. 
  
  > Remarque : Ce n'est pas la peine de renommer toutes les autres questions dans le cas où vous souhaitez intercaler une nouvelle question.

- **Choisissez le type de question** parmi ceux disponibles. Voici les types proposés par SurveyJS qui sont compatibles avec Phish&Tips pour le moment:
  - **boolean** : Propose un choix Vrai/Faux.
  - **radiogroup** : Affiche des options sous forme de boutons radio.
  - **checkbox** : Affiche une liste de cases à cocher (plusieurs réponses possible).
  - **dropdown** : Utilise une liste déroulante pour sélectionner une réponse.
  - **text** : Permet à l'utilisateur de saisir une réponse libre (non vérifiable).
  - **rating** : Permet de donner une note ou un score.
  - **matrix** : Affiche plusieurs sous-questions dans un tableau.
  - **imagepicker** : Affiche plusieurs images qui constituent les réponses.
  - **ranking** : Affiche des options sous forme de propositions à classer dans un certain ordre.

> **Remarque :**  
> Les noms des types de questions sont explicites. Sélectionnez celui qui correspond le mieux à vos besoins.

- **Exemple d'ajout d'une nouvelle question :**

  ```json
  {
    "type": "radiogroup",
    "name": "question7",
    "title": "Votre nouvelle question ici ?",
    "isRequired": true,
    "choices": ["Option 1", "Option 2", "Option 3"],
    "correctAnswer": "Option 1"
  }
> Remarque : pour le type `"checkbox"` la valeur `"other"` est parfois ajoutée parmi les `"correctAnswer"`par défaut, veillez à le retirer directement dans le fichier `json` si vous ne souhaitez pas l'inclure aux réponses de la question, cela pourrait fausser les bonnes réponses souhaitées.


- **Eléments essentiels à la construction de la question**

    Parmi les diffférents attributs disponibles pour la configuration de votre question, il est nécessaire d'avoir au moins :
    ```json
    {
        "type": "",
        "name": "",
        "title": "",
        "choices": "pour certains types comme radiogroup ou checkbox",
        "hidenumber": true,
        "correctAnswer": "non vide sinon aucune réponse correcte ne sera enregistrée"
    }

> Remarque : Il est possible de rajouter également bon nombre d'autres attributs à ces questions comme le fait de pouvoir rendre une question visible ou non selon une condition par exemple. Pour ceci vous pouvez vous renseigner sur la documentation de SurveyJS : https://surveyjs.io/survey-creator/documentation/overview.


### 4. Ajouter une Question de Type Expression pour le Détail de la Réponse

Pour fournir des explications détaillées sur la réponse apportée à la question, ajoutez une question de type **expression**.

**Respectez la numérotation** :  
Si la dernière question d'explication porte le nom `"info6"`, la nouvelle devra être nommée `"info7"`.
Il faut également que l'explication porte le même numéro que la question à laquelle il est associé pour que l'affichage soit cohérent et respecté. Si la question porte le nom `"question7"`, la question d'explication (l'information) devra être nommée `"info7"`.

**Rendez-la visible ou non au moment de la question** :  
L'attribut `"visible": true or false"` vous permettra de définir si l'information est affichée à l'utilisateur au moment de la question ou non.

- **Exemple d'ajout d'une question de type expression :**

    ```json
    {
    "type": "expression",
    "name": "info7",
    "visible": "false",
    "title": "Info :",
    "description": "Détail sur la réponse apportée à la question 7.",
    "hideNumber": true
    }

> Remarque : Ce type de question permet également de créer les contextes associés aux questions. N'hésitez pas à en rajouter si besoin en précisant dans le nom de la question "expression" : `"contextX"` X le numéro correspondant à la question du quiz.
### 4. Ajouter une Question de Type Image ou Vidéo pour une illustration de la question : 
De la même manière que pour les sections d'informations, les mêmes règles de numérotation doivent être suivies. L'image peut être ajoutée en-dessus ou en-dessous de la question en fonction des besoins.

**Respectez la numérotation** :  
Si la dernière image porte le nom `"image6" ou "video6"`, la nouvelle devra être nommée `"image7" ou "video7"`.
Il faut également que l'image porte le même numéro que la question à laquelle il est associé pour que l'affichage soit cohérent et respecté. Si la question porte le nom `"question7"`, l'image devra être nommée `"image7" ou "video7"`.

- **Exemple d'ajout d'une question de type image ou vidéo :**

    ```json
    {
        "type": "image",
        "name": "image1 or video1",
        "imageLink": "/var/formation/data/quiz/img_ou_video/le_nom_de_la_photo_ou_video_déposée",
        "contentMode": "image or video",
        "imageHeight": "auto",
        "imageWidth": "25%"
    }

> Remarque : Il est important d'adapter l'attribut `"imageWidth"` pour faire en sorte que l'image ne prenne pas toute la page mais soit visible par l'utilisateur. Nous vous conseillons de lui attribuer une valeur allant de `10%` à `30%` selon les images utilisées pour avoir un rendu visuel exploitable.

> Remarque : Voir procédure d'import de médias dans le projet pour permettre le chargement des images.

### 6. Enregistrer et Intégrer le JSON Modifié

Une fois les modifications effectuées, vous devez enregistrer le fichier JSON mis à jour et l'intégrer dans le projet.

#### Étapes :
1. **Copier le JSON** depuis l'éditeur SurveyJS en cliquant sur l'onglet **JSON Editor** et en sélectionnant tout le contenu.
2. **Enregistrer le fichier** en local avec le nom approprié, par exemple :  
   - `quiz_updated.json`
3. **Introduire le fichier JSON dans le dossier `"formation/data/quiz"`** :
   - Accédez au répertoire de votre projet contenant les quiz.
   - Remplacez ou ajoutez le fichier JSON mis à jour dans `"formation/data/quiz"`.

### 7. Enregistrer et Vérifier l'Introduction de la Question

#### Étapes :
   - Relancer l’application en utilisant la procédure de construction du projet de nouveau.
   - Vérifier que la nouvelle question s'affiche bien avec le bon format et les bonnes options.
   - Tester la question en répondant et en s'assurant que tout fonctionne correctement.

### 8. Éléments de vérification :
- **Fichiers JSON** : Vérifier qu'ils sont bien stockés dans le dossier `"formation/data/quiz"` et que la syntaxe JSON est correcte.
- **Images & Médias** : S'assurer que les images et vidéos utilisées sont bien référencées et accessibles au bon format (base 64) en utilisant les liens de la manière décrite plus tôt : "/var/formation/data/quiz/`img ou video`/`le_nom_de_la_photo_ou_video_déposée`".
- **Numérotation des questions** : Confirmer que les noms des nouvelles questions respectent la logique du quiz (`questionX`, `infoX`, `imageX`, `videoX` etc.).
- **Affichage correct** : Vérifier que la question est bien visible et qu'elle ne cause pas d'erreurs d'affichage.
- **Comportement interactif** : Tester la réponse pour s’assurer que la logique du quiz fonctionne comme prévu.

`En cas de problème n'hésitez pas à contacter l'un des membres de l'équipe projet afin de corriger le problème survenu.`