# Conversions de longueurs — CM2

Une page web autonome pour s'entraîner aux conversions d'unités de longueur, du millimètre au kilomètre (cycle 3). Les énoncés sont tirés au hasard à chaque exercice, la correction est immédiate et explique le raisonnement en colonnes plutôt que de donner seulement la bonne réponse.

Un seul fichier HTML : aucune installation, aucune dépendance, aucun accès réseau. Il s'ouvre par double-clic et fonctionne hors ligne.

## Démarrer

**En local** — télécharger `exos-longueurs.html` et l'ouvrir dans un navigateur.

**En ligne** — renommer le fichier en `index.html`, puis activer GitHub Pages (`Settings` → `Pages` → branche `main`, dossier `/root`). La page est servie à l'adresse `https://<utilisateur>.github.io/<dépôt>/`.

## Les exercices

Sept types, utilisables séparément ou mélangés :

| Type | Exemple d'énoncé | Ce qu'il travaille |
| --- | --- | --- |
| Convertir | `24,2 km = … hm` | le déplacement dans le tableau de conversion |
| Unité manquante | `66 dam = 6 600 …` | retrouver l'unité à partir du facteur |
| Comparer | `9 hm 7 dam … 970 m` | ramener deux mesures à une unité commune |
| Ranger | quatre mesures à ordonner | comparer des mesures d'unités différentes |
| Nombre à virgule | `7 dam 23 dm = … dam` | écrire une mesure composée en décimal |
| Chiffre d'une unité | `dans 4,138 hm, quel chiffre représente les mètres ?` | lire la position d'un chiffre |
| Paires identiques | six mesures à associer deux par deux | reconnaître des écritures équivalentes |

Chaque correction détaille la démarche. Pour une conversion : le nombre de colonnes franchies, le sens du déplacement, le facteur et le calcul. Pour une comparaison ou un rangement : les mesures converties dans une même unité. Pour les paires : la valeur commune de chaque couple.

La page affiche un score et un compteur de série, et propose un tableau de conversion repliable en guise d'aide.

## Qualité des énoncés

Les générateurs rejettent et retirent tant que l'énoncé ne respecte pas ces contraintes :

- la mesure de départ vaut toujours au moins 1 dans son unité (pas d'énoncé commençant par `0,…`) ;
- au plus trois décimales et six chiffres avant la virgule ;
- les mesures composées portent sur des unités proches (`7 m 45 cm`, `2 km 350 m`), jamais sur des écarts fantaisistes ;
- dans l'exercice des paires, les trois valeurs sont distinctes, donc un seul appariement est correct.

## Sous le capot

Tout tient dans le bloc `<script>` en fin de fichier.

**Pas de virgule flottante.** Chaque mesure est stockée en millimètres sous forme d'entier. L'affichage dans une unité se fait en déplaçant la virgule dans la chaîne de chiffres, jamais par une division. Les additions du type `0,1 + 0,2` et leurs erreurs d'arrondi ne peuvent donc pas se produire.

**Comparaison des réponses.** La saisie est normalisée avant d'être comparée : espaces et espaces insécables retirés, point accepté à la place de la virgule, zéros inutiles supprimés. `2350`, `2 350` et `2350,00` sont donc acceptés de la même façon.

**Points d'entrée pour modifier la page :**

| Élément | Rôle |
| --- | --- |
| `U` | le tableau des unités et leur exposant par rapport au millimètre |
| `gConv`, `gUnit`, `gComp`, `gRang`, `gVirg`, `gChif`, `gPair` | un générateur par type d'exercice |
| `MODES` | les boutons de sélection du type |
| `showFb` | le texte des corrections |
| `:root` dans la feuille de style | les couleurs (vert pour les grandes unités, orange pour le mètre, violet pour les petites) |

Ajouter un type d'exercice revient à écrire un générateur qui renvoie `{kind, label, q, sol, ui}`, à l'inscrire dans `GENS` et `MODES`, et à ajouter sa branche dans `showFb`.

## Contenu du dépôt

```
exos-longueurs.html              l'application, en un seul fichier
tableaux-conversion-vierges.pdf  (facultatif) tableaux vierges à imprimer
LICENSE
README.md
```

Le PDF contient douze tableaux de conversion vides, à deux lignes (départ / arrivée), pour poser les exercices sur papier.

## Licence

Ce projet est distribué sous licence **GNU General Public License v3.0 ou ultérieure** (`GPL-3.0-or-later`).

Pour ajouter le texte de la licence sur GitHub : `Add file` → `Create new file` → saisir `LICENSE` comme nom, puis choisir le modèle **GNU General Public License v3.0** proposé à droite. Le texte officiel est inséré tel quel.

Le fichier HTML porte déjà l'avis de licence en en-tête ; il reste à y remplacer `<VOTRE NOM>` par le nom du détenteur du copyright.

> Ce programme est un logiciel libre : vous pouvez le redistribuer et/ou le modifier selon les termes de la Licence publique générale GNU publiée par la Free Software Foundation, soit la version 3 de cette licence, soit (à votre choix) toute version ultérieure.
>
> Ce programme est distribué dans l'espoir qu'il sera utile, mais SANS AUCUNE GARANTIE ; sans même la garantie implicite de QUALITÉ MARCHANDE ou d'ADÉQUATION À UN USAGE PARTICULIER. Voyez la Licence publique générale GNU pour plus de détails.
>
> Vous devriez avoir reçu une copie de la Licence publique générale GNU avec ce programme. Si ce n'est pas le cas, voyez <https://www.gnu.org/licenses/>.
