# Abaque de Smith

Abaque de Smith interactif pour le cours d'hyperfréquences (BUT Mesures Physiques). Il remplace le travail au compas et au crayon : on place un point sur l'abaque et on lit directement l'impédance, le coefficient de réflexion, le ROS et les tensions.

Le site est en ligne : <https://abaque-de-smith.poticarre.workers.dev>

## Fonctions

- **Saisie** par la charge L ou par l'entrée E (bascule Charge / Entrée), au clic, au glissement ou en tapant Z, z ou Γ.
- **Cercle de |Γ| constant** (donc de ROS constant) à la place du coup de compas.
- **Points L et E** séparés d'une distance d (en λ), vers le générateur ou vers la charge.
- **Verrouillage** de |Γ| et/ou de l'angle de Γ. Les deux cases cochées bloquent le point, ce qui permet de zoomer et de déplacer la vue sans le perdre.
- **Tensions** V⁺, V⁻ et V en valeurs normalisées (|V⁺| = 1), avec affichage optionnel des phaseurs sur l'abaque : O′O = V⁺, OL = V⁻, O′L = V.
- **Valeurs en volts** : on impose la valeur réelle de |V⁺|, |V⁻| ou |V| en L ou en E, et toutes les autres s'en déduisent.
- **Points fixés** (jusqu'à 20), conservés dans le navigateur, avec la distance entre points successifs.
- Grille fine, grille d'admittance, point y (λ/4), zoom jusqu'à 12×, copie des résultats.

## Conventions

- Γ = (z − 1)/(z + 1), avec z = Z/Z₀. Ligne supposée sans pertes.
- Tourner de d vers le générateur : Γ(d) = Γ_L · e^(−j4πd).
- Sur l'abaque, |V| est la distance entre le point de gauche O′ (Γ = −1) et le point Γ. On a |V|max = 1 + |Γ| et |V|min = 1 − |Γ|.
- V⁺ est pris réel. Seuls les modules sont mesurables.

## Structure du dépôt

Un seul fichier, `index.html`, sans dépendance ni étape de build (HTML, CSS et JavaScript). On peut l'ouvrir directement dans un navigateur.

## Déploiement

Le site est servi par Cloudflare à partir de ce dépôt. Un commit sur `main` met le site à jour.

## Licence

Aucune licence n'est précisée pour l'instant.
