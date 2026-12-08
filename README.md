# KhodhraGo – application Flutter (cahier des charges complet)

Design, couleurs, police Nunito et images du prototype conservés (assets/img).
Stack du cahier des charges : Flutter + Firebase Auth + Cloud Firestore (temps réel) + Firebase Storage,
provider, image_picker, cached_network_image, intl.

## Rôles et écrans
- **Client** : accueil (recherche, régions, Frais du jour, Promo du jour, catégories, populaires), comparateur de prix
  (catégorie + région, tri croissant, « meilleur prix »), détail produit (date de récolte, vendeur, région, note, avis,
  comparaison par région), panier, validation (adresse, frais de livraison, paiement à la livraison), suivi en temps réel
  (En attente → Confirmée → En route → Livrée), historique, avis ⭐ après livraison, profil.
- **Vendeur** : tableau de bord (stats), CRUD produits (photo, unité kg/botte, stock, récolte, promo prix barré + dates),
  commandes reçues (confirmer / refuser / assigner à un livreur de la région).
- **Livreur** : commandes assignées, statuts Récupérée → En route → Livrée.
- Frais de livraison : 5 DT (même région) + 3 DT si les régions diffèrent. 24 gouvernorats. Une commande par vendeur.

## Mise en route
```bash
flutter create . --org tn.khodhrago --project-name khodhrago
dart pub global activate flutterfire_cli
flutterfire configure            # ou placer google-services.json dans android/app/
flutter pub get
flutter run
```
1. Console Firebase : activer **Authentication (E-mail/Mot de passe)**, **Firestore** et **Storage**.
2. Coller `firestore.rules` et `storage.rules` dans la console.
3. Android : minSdk 23 ; ajouter `INTERNET` dans AndroidManifest (release) et le plugin google-services.
4. Au 1er lancement client, le catalogue vide est rempli automatiquement (8 légumes × Tunis/Sfax/Nabeul, prix du prototype).
   Un vendeur peut aussi générer ses produits depuis Profil.

## Scénario de démo
Créer 3 comptes (client, vendeur, livreur, même région) → client commande → vendeur confirme et assigne
→ livreur met à jour le statut → client suit en direct puis laisse un avis.

Remarque : code écrit sans compilateur disponible ; au premier `flutter run`, corriger d'éventuelles erreurs mineures.
