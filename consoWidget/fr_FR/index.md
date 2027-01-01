# Suivi Conso Widget

## Présentation

Le plugin Conso Widget permet d'afficher les tuiles et les graphiques de Suivi Conso dans le Dashboard ainsi que dans les designs.

Par défaut, les tuiles sont affichées **sans iframe**, avec leur présentation d'origine. Chaque tuile ne charge que les données dont elle a besoin : l'affichage est plus rapide. Un **design moderne** est également disponible.

> **Le plugin ne fonctionne pas sans sa dépendance principale, le plugin Suivi Conso.**

Page de configuration d'un équipement :
![Screenshot](../images/ConfigurationEquipement.png)

![Screenshot](../images/ConfigurationEquipement2.png)

Exemple de graphique :
![Screenshot](../images/ExempleGraph.png)

## Configuration du plugin

![Screenshot](../images/Configuration.png)

![Screenshot](../images/Configuration2.png)

### Affichage des tuiles

Ce réglage s'applique à tous les équipements qui n'ont pas leur propre réglage.

| Choix | Description |
|---|---|
| Tuiles d'origine, sans iframe (par défaut) | Présentation du dashboard Suivi Conso, avec un chargement plus rapide. |
| Design moderne | Nouvelles tuiles plus graphiques, adaptées au thème Jeedom. |
| Ancien mode iframe (secours) | Fonctionnement des versions précédentes, à utiliser en cas de problème d'affichage. |

### Options du mode iframe

Les réglages suivants ne servent que pour l'ancien mode iframe :

* **Protocole si détection d'une URL** : indiquez si votre accès est en http ou en https.
* **En mode iframe, utiliser iframe plutôt que embed** : à cocher si les tuiles ne s'affichent pas sur certains navigateurs (notamment Safari sur les matériels Apple).
* **Mode Debug** : affiche des informations pour aider au débogage.

## Configuration d'un équipement

* **Équipement Suivi Conso** : l'équipement dont les données sont affichées.
* **Affichage** : « Comme la configuration du plugin », « Tuile d'origine », « Design moderne » ou « Ancien mode iframe ». Vous pouvez ainsi mélanger les styles sur un même dashboard.
* **Type de widget** : le contenu de la tuile.

Les types de tuiles disponibles sont :

* Tableau prix
* Tableau consommation (avec les prévisions quand l'année précédente contient des données)
* Gauge puissance
* Tableau variation
* Consommation du jour
* Statistiques (proposé à partir de deux équipements Suivi Conso, dont un configuré comme Total)
* 7 derniers jours, 4 dernières semaines, 12 derniers mois
* 7 derniers jours Euro, 4 dernières semaines Euro, 12 derniers mois Euro
* 12 derniers mois TTC
* Degré jour unifié par an
* Pluriannuel, Pluriannuel en € (HT)

## Design moderne

Le design moderne concerne les équipements **électriques** sur le **dashboard**. Les équipements eau, gaz et fioul, ainsi que l'affichage mobile, conservent les tuiles d'origine.

![Screenshot](../images/ConsoWidget_tuileGraphique.png)

### Une seule tuile pour toutes les périodes

Les types « 7 jours », « 4 semaines », « 12 mois » (kWh, Euro et TTC) et « Pluriannuel » ouvrent la même tuile. Le type choisi détermine seulement la période et la vue affichées au départ. Vos choix sont ensuite mémorisés par le navigateur.

Périodes disponibles : **7 jours, 4 semaines, 12 mois, Pluriannuel**.

| Vue | Contenu |
|---|---|
| kWh | Consommation, avec comparaison à l'année précédente hors Pluriannuel. |
| € HT | Coût de l'énergie hors taxes et hors abonnement. |
| € TTC | Coût de l'énergie avec TVA, plus les taxes variables affichées séparément. |
| °C | Températures minimum, moyenne et maximum. |
| DJU | Degrés jour unifiés pour le chauffage et la climatisation. |

Dans les vues kWh et € , l'icône thermomètre permet de superposer la température moyenne.

### Taxes et abonnement en € TTC

* Sur **7 jours et 4 semaines**, le montant comprend l'énergie, la TVA et les taxes variables.
* Sur **12 mois et Pluriannuel**, il comprend aussi les taxes fixes et l'abonnement.
* Pour un équipement enfant dont l'option **Application abonnement** est décochée dans Suivi Conso, l'abonnement n'est pas compté. La légende indique alors « Taxes fixes ».

### Consommation du jour

Les heures pleines sont affichées en bleu foncé et les heures creuses en bleu clair. En Tempo, les couleurs des périodes Tempo sont conservées.

## Bon à savoir

* Après une mise à jour du plugin, rechargez la page avec **Ctrl+F5**.
* Si vous utilisiez la case « graphique natif » d'une version précédente, sélectionnez **Design moderne**.
* Sans iframe, les tuiles ne relancent pas le démon de Suivi Conso et n'affichent pas les alertes de paramétrage de ce plugin.
* Les tuiles s'appuient sur Suivi Conso : après une mise à jour de celui-ci, vérifiez leur affichage.

## Dépannage du mode iframe

Cette section ne concerne que l'**ancien mode iframe**.

Si les tuiles restent vides avec une erreur de connexion, il faut régler le paramètre X-Frame-Options dans le serveur Apache. Pour cela, allez dans Réglages / Système / Configuration / onglet >_OS/DB / >_ Administration Système : Apache sécurisé.

![Screenshot](../images/OSDB.png)
![Screenshot](../images/Apache_securise.png)
