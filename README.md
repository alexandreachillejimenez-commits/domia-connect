# Site Domia Connect

Site vitrine de Domia Connect, électricien à Paris 14e (06 07 09 06 92).

## Les deux sites prêts à mettre en ligne

| Dossier | Aspect |
| --- | --- |
| `site-reference/` | Version bleue : photo plein écran et formulaire « Être rappelé » dès l'accueil. |
| `site-moderne/` | Version violette : fond clair, titre centré et trois photos. |

Chaque dossier se suffit à lui-même : un `index.html` et un dossier `img/`. Aucune étape de construction. Les deux versions ont le même contenu et s'adaptent au téléphone et à la tablette.

### Avant la mise en ligne

Ouvrez `index.html` et allez tout en bas, au bloc `window.SITE`. Le téléphone est déjà renseigné. Il reste quatre lignes à remplir entre les guillemets :

```js
window.SITE = {
  telephone: "06 07 09 06 92",
  email: "",                 // adresse de contact
  horaires: "",              // jours et heures d'ouverture
  directeurPublication: "",  // nom du responsable du site
  hebergeur: ""              // nom et adresse de l'hébergeur
};
```

Ces valeurs se placent d'elles-mêmes partout dans la page (bandeau, contact, pied de page, mentions légales). Les liens du téléphone composent le numéro.

### Mettre en ligne

Le dossier choisi se dépose tel quel chez n'importe quel hébergeur de sites statiques. Le plus rapide : glisser le dossier sur https://app.netlify.com/drop, puis relier le nom de domaine du client.

### À savoir

- Formulaires : tant que `email` est vide, l'envoi affiche un message qui invite à appeler. Une fois l'adresse remplie, l'envoi ouvre la messagerie du visiteur avec la demande prête à partir. Pour recevoir les demandes sans passer par la messagerie du visiteur, il faut relier le formulaire à un service d'envoi.
- Photos : images d'illustration venant d'Unsplash, à remplacer par des photos de chantiers du client. La galerie est présentée comme des idées, pas comme des réalisations.
- Rien d'inventé : pas d'avis clients, pas de montants, pas de qualifications ni d'assurances tant que le client ne les a pas fournis.
- Mentions légales (forme, capital, RCS, SIRET, TVA, adresse) : tirées du registre public, à faire valider par le client.

## Première maquette

`index.html`, à la racine, est la première maquette (bleu nuit et ambre), conservée pour mémoire.

Le site tient dans un seul fichier, `index.html`, sans dépendance ni étape de construction. Pour le voir, ouvrez ce fichier dans un navigateur. Seules les polices sont chargées depuis Google Fonts.

## Ce qui reste à compléter

Les passages surlignés en jaune dans la page (classe `d-todo`) sont des informations à obtenir du client :

- téléphone, adresse e-mail, jours et horaires ;
- tarifs et conditions ;
- assurances (décennale, responsabilité civile) et qualifications ;
- photos de chantiers, avis clients et note Google ;
- secteurs voisins desservis ;
- directeur de la publication et hébergeur ;
- logo définitif (celui de la page est provisoire).

Les mentions légales (forme, capital, RCS, TVA, code APE, adresse du siège) viennent du registre public et sont à faire valider par le client.

## Avant la mise en ligne

- Le formulaire de devis est une démonstration : il affiche une confirmation mais n'envoie rien. Il faut le relier à un service d'envoi de mails.
- Les liens « Appeler » pointent vers `#devis` tant que le numéro de téléphone n'est pas connu.
