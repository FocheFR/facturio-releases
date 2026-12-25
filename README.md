# Facturio

Application de bureau Windows pour piloter son budget, ses charges fixes, ses crédits, ses justificatifs PDF et son patrimoine **100 % en local**, sans cloud ni abonnement.

## Fonctionnalités principales

- **Tableau de bord & Budgets :** suivi du reste à vivre, taux d'effort, livrets d'épargne, plafonds mensuels par catégorie, camembert des dépenses courantes et solde prévisionnel (incluant les opérations CB à venir ou le solde disponible banque).
- **Synchronisation bancaire (DSP2 / Enable Banking) :** synchronisation automatique au démarrage, historique jusqu'à 6 mois, association manuelle multi-mois avec mémorisation des marchands, choix de portée au changement de catégorie (transaction seule ou tout le marchand), libellés et notes chiffrées synchronisés partout, et nettoyage partiel de l'historique par date.
- **Revenus avancés & Prévisionnel (6 à 12 mois) :** catégories de revenus personnalisables, archivage / date de fin pour un ancien emploi (conservé dans l'historique et les bilans sans fausser les revenus actifs), revenus récurrents à montant variable détectés sur le libellé bancaire d'origine, et option de décalage fin de mois (salaires reçus du 25 au 31 comptabilisés sur le mois suivant).
- **Calendrier, Charges & Crédits :** suivi des échéances mensuelles, date de début personnalisable, masquage d'une occurrence unique sans supprimer l'abonnement, et module Crédits & Échéancier complet (capital restant dû, date de fin, taux d'endettement, et liaison d'une mensualité d'assurance emprunteur séparée).
- **Patrimoine & Coffre-fort PDF :** vue consolidée des comptes, livrets, placements et crédits avec historique rétroactif (saisie manuelle ou reconstitution depuis l'historique bancaire), et archivage chiffré de vos factures PDF liées aux paiements.
- **Bilans PDF & Envoi automatique par e-mail :** export PDF mensuel et bilan annuel complet sur 12 mois, avec envoi automatique par e-mail chaque fin de mois (et bilan annuel joint dans le même e-mail en décembre) via votre serveur SMTP chiffré TLS 1.2+ (préréglages Gmail, Outlook, Orange, Free, Yahoo).
- **Confort d'utilisation :** thèmes clair et sombre, mode discret (`Alt + H`, incluant le masquage des infobulles sensibles), palette de recherche rapide (`Ctrl + K`), visite guidée interactive, et interface adaptée aux écrans 1080p, 2K et 4K.

## Téléchargement et installation

**Prérequis :** Windows 10 ou Windows 11 (64 bits).

1. Rendez-vous sur la page de la [dernière version disponible](https://github.com/FocheFR/facturio-releases/releases/latest).
2. Dans la section **Assets**, téléchargez le fichier `Facturio-Setup-1.8.2.exe` (ou la version la plus récente).
3. Double-cliquez sur l'installeur et suivez l'assistant (**Suivant → Installer**).
   - Aucun droit administrateur n'est requis : Facturio s'installe dans votre session utilisateur (`%LocalAppData%\Facturio`).
   - Des raccourcis sont créés sur le Bureau et dans le Menu Démarrer.

### Avertissement Windows SmartScreen au premier lancement

Facturio étant un logiciel indépendant distribué gratuitement sans certificat commercial payant de signature de code, Windows affiche un écran bleu *« Windows a protégé votre ordinateur »* lors du premier lancement de l'installeur :

1. Cliquez sur **Informations complémentaires**.
2. Cliquez sur **Exécuter quand même**.

### Vérifier l'intégrité du fichier (optionnel)

Chaque version est accompagnée d'un fichier `SHA256SUMS.txt` et de sa signature cryptographique hors-ligne `SHA256SUMS.txt.sig` (Ed25519). Vous pouvez vérifier l'empreinte du fichier téléchargé dans PowerShell avant de le lancer :

```powershell
Get-FileHash .\Facturio-Setup-1.8.2.exe -Algorithm SHA256
