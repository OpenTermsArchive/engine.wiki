## Configuration et personnalisation du processus d’inscription à une newsletter.

### 1. Formulaire d’inscription

Pour gérer les formulaires d’inscription à une liste il faut se rendre dans la gestion des contacts de SendInBlue, onglet formulaires.

À savoir :

- le formulaire est personnalisable mais les styles des composants ne peuvent pas être partagés entre les différents formulaires.
- il est possible d’héberger le formulaire via une iframe ou d'héberger son code HTML, ce qui permet d’avoir une URL un peu plus sympa que celle fournie par SIB (exemple d'URL fournie : `https://98bb6346.sibforms.com/serve/MUIEANTvK_dtMLVRz_xtj6utdLo6rJQpaKP3R32MTfDtK028mLBjKy6N53SbZMQc7bUT71GCCJ5DRg2Q4i1xuDZUVqxJEJsUWZZMMLqXiYoD2zqUgRY5vaLA7TkG2LU5VwM36G1XTD89IqC6rbMQLI4hZyTgxJrDAr4nHxKopKbNnNnhKBowPV09ra4sxQXyAax2L2LdAnXU63r0`).

### 2/ Page de validation d'inscription

Une page est fournie par défaut (https://sibforms.com/confirmation/success/subscription/double?locale=fr). On peut éditer les textes dans SendInBlue mais son style n’est pas modifiable.

Il est possible de paramétrer une page de son choix (ce qui permet de la personnaliser). Imaginons par exemple une URL de ce type : `https://www.opentermsarchives.org/subscription/validate`.

### 3/ Email de confirmation

Un template d’email est utilisable mais il doit avoir deux caractéristiques obligatoires : un tag « option » et un lien « double opt-tin ». Voir [la doc](https://help.sendinblue.com/hc/fr/articles/360019540880-Cr%C3%A9er-un-template-de-confirmation-double-opt-in-pour-un-formulaire-Sendinblue) à ce sujet.

### 4/ Page de confirmation

Une page est fournie par défaut ([exemple](https://sibforms.com/serve/confirmation/subscription/MUIEAC3lu4aHYGZiJSklOXqZ-vD1IJiaXmMYDR1_c6x_OlayPZUTAbM1p_eC7-O1d6lfOwrpEPd9P_mqJjwcnZEUWZ14K1TWhCRt91vvUKmnMK2gBYF8xFGKkyu5h_QNY960c17HFTSfKsROyycK0r7-zle24CYW6d-HQZVj2UVNqpdGbi1BbrXOVn_Eys5e88oXAJYL-McqTlBigb9-k-UyaxWVg2Bq3kEPgqghs6WgOM49)). On peut éditer les textes dans SendInBlue mais son style n’est pas modifiable.

Il est possible de paramétrer une page de son choix (ce qui permet de la personnaliser). Imaginons par exemple une url de ce type : `https://www.opentermsarchives.org/subscription/success`.



