SKBIJOUTERIE — DOSSIER COMPLET (VERSION LOCALE)

CONTENU
- index.html : boutique publique, catalogue et formulaire de demande de rachat.
- admin.html : stock, commandes, demandes de rachat et création de tickets.
- style.css : design noir et or, adapté aux téléphones.
- app.js / admin.js : fonctionnement.
- config.js : nom du vendeur, téléphone et code administrateur.

OUVRIR
1. Décompressez le ZIP.
2. Ouvrez index.html pour voir la boutique.
3. Ouvrez admin.html pour l'administration.
4. Le code initial est CHANGE-MOI-2027. Modifiez adminPin dans config.js avant toute utilisation.

FONCTIONS
- Ajouter, modifier, supprimer, publier ou masquer des bijoux.
- Catégories or/argent uniquement (aucune montre).
- Enregistrer une commande et l'accepter/refuser.
- Marquer un paiement comme reçu après vérification manuelle.
- Recevoir les demandes de rachat avec le téléphone du revendeur.
- Créer un ticket de vente ou de rachat, puis imprimer ou enregistrer en PDF.

IMPORTANT — LIMITES DE CETTE VERSION
Cette version est un prototype local : les données sont enregistrées dans le navigateur (localStorage).
Les données ne sont pas synchronisées entre les appareils et les visiteurs ne partagent pas automatiquement les commandes avec l'administrateur. Ne publiez pas cette version comme système de vente réel sans backend sécurisé.
Le code administrateur local n'est pas une protection suffisante pour un site public.
Firebase n'est pas encore branché dans ces fichiers. Pour la mise en production, il faudra connecter Firebase Authentication, Firestore et un stockage d'images, puis configurer des règles de sécurité strictes. Ne jamais utiliser de règles Firestore ouvertes à tous.
Les paiements Wave / Orange Money ne sont pas automatiquement confirmés : l'administrateur doit vérifier le paiement ou intégrer un prestataire officiel.
Le ticket est un justificatif de transaction, pas une preuve absolue de propriété ni une garantie contre le vol. N'indiquez un poids ou un titre de métal que s'il a été réellement vérifié.

MISE À JOUR ACCUEIL / ADMINISTRATION
- L'accueil public ne présente plus de bouton Administrateur.
- Le public choisit entre Espace Client et Espace Revendeur.
- L'administration reste accessible directement via admin.html.
- Gestion des catalogues/collections par nom, ajout de photo depuis l'ordinateur, publication/masquage.
- Les photos sélectionnées sont enregistrées localement dans le navigateur : prototype seulement.
