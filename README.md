# Facturio

Application de bureau Windows pour piloter son budget, ses charges fixes, ses crédits, ses justificatifs PDF et son patrimoine 100 % en local, sans cloud ni abonnement.

## Fonctionnalités principales

- **Tableau de bord, Budgets & Alertes proactives** : suivi du reste à vivre, taux d'effort, livrets d'épargne, plafonds mensuels par catégorie, camembert des dépenses courantes, solde prévisionnel (incluant les opérations CB à venir ou le solde disponible banque) et détection automatique des hausses d'abonnements et doublons bancaires.
- **Synchronisation bancaire (DSP2 / Enable Banking)** : synchronisation automatique au démarrage, historique jusqu'à 6 mois, association manuelle multi-mois avec mémorisation des marchands, choix de portée au changement de catégorie (transaction seule ou tout le marchand), libellés et notes chiffrées synchronisés partout, export CSV filtré sécurisé et nettoyage partiel de l'historique par date.
- **Revenus avancés, Prévisionnel (6 à 12 mois) & Simulateur « Et si… »** : catégories de revenus personnalisables, dates de début et de fin / archivage pour un contrat ou un ancien emploi, revenus récurrents à montant variable détectés sur le libellé bancaire d'origine, option de décalage fin de mois (salaires reçus du 25 au 31 comptabilisés sur le mois suivant), et simulateur de scénarios budgétaires **Réel vs Simulé** sans modifier vos données.
- **Calendrier, Charges & Crédits** : suivi des échéances mensuelles, date de début personnalisable, masquage d'une occurrence unique sans supprimer l'abonnement, et module Crédits & Échéancier complet (capital restant dû, date de fin, taux d'endettement, liaison d'une mensualité d'assurance emprunteur séparée et simulateur de nouveau crédit / remboursement anticipé).
- **Patrimoine & Coffre-fort PDF intelligent** : vue consolidée des comptes, livrets, placements et crédits avec historique rétroactif (saisie manuelle ou reconstitution depuis l'historique bancaire), archivage chiffré de vos factures PDF avec pré-remplissage local automatique (montant TTC, date, émetteur, catégorie et rapprochement en un clic) et export CSV filtré des paiements.
- **Bilans PDF & Envoi automatique par e-mail** : export PDF mensuel et bilan annuel complet sur 12 mois, avec envoi automatique par e-mail chaque fin de mois (et bilan annuel joint dans le même e-mail en décembre) via votre serveur SMTP chiffré TLS 1.2+ (préréglages Gmail, Outlook, Orange, Free, Yahoo).
- **Confort d'utilisation** : thèmes clair et sombre, mode discret (`Alt + H`), palette de recherche rapide (`Ctrl + K`), visite guidée interactive, et interface adaptée aux écrans 1080p, 2K et 4K.

## Téléchargement et installation

**Prérequis** : Windows 10 ou Windows 11 (64 bits).

1. Rendez-vous sur la page de [la dernière version disponible](https://github.com/FocheFR/facturio-releases/releases/latest).
2. Dans la section **Assets**, téléchargez le fichier `Facturio-Setup-1.9.1.exe` (ou la version la plus récente).
3. Double-cliquez sur l'installeur et suivez l'assistant (*Suivant → Installer*).
  - Aucun droit administrateur n'est requis : Facturio s'installe dans votre session utilisateur (`%LocalAppData%\Facturio`).
  - Des raccourcis sont créés sur le Bureau et dans le Menu Démarrer.

### Avertissement Windows SmartScreen au premier lancement

Facturio étant un logiciel indépendant distribué gratuitement sans certificat commercial payant de signature de code, Windows affiche un écran bleu « Windows a protégé votre ordinateur » lors du premier lancement de l'installeur :

1. Cliquez sur **Informations complémentaires**.
2. Cliquez sur **Exécuter quand même**.

### Vérifier l'intégrité du fichier (optionnel)

Chaque version est accompagnée d'un fichier `SHA256SUMS.txt` et de sa signature cryptographique hors-ligne `SHA256SUMS.txt.sig` (Ed25519). Vous pouvez vérifier l'empreinte du fichier téléchargé dans PowerShell avant de le lancer :

```powershell
Get-FileHash .\Facturio-Setup-1.9.1.exe -Algorithm SHA256
```

L'empreinte affichée doit correspondre exactement à celle indiquée dans `SHA256SUMS.txt`.

Clé publique Ed25519 officielle de signature des releases :

```text
1934466d9733709930703634a57a689c9558841a5993c3e11f8abce439990547
```

## Mises à jour

Facturio vérifie automatiquement la disponibilité de nouvelles versions dans l'onglet **Mises à jour** de l'application :

- Si une mise à jour est disponible, cliquez sur **Télécharger et installer la mise à jour** pour lancer l'installation automatique (un lien de téléchargement manuel reste également disponible si besoin).
- À partir de la v1.8.3, l'application vérifie automatiquement la **signature cryptographique Ed25519** (`SHA256SUMS.txt.sig`) ainsi que l'**empreinte SHA-256** de l'installeur dans un dossier privé verrouillé avant tout lancement.
- Vos données locales et votre base chiffrée ne sont jamais effacées lors d'une mise à jour.

## Confidentialité et données locales

- **100 % local** : votre base de données SQLite, vos comptes et vos justificatifs PDF restent uniquement sur votre ordinateur (`%LocalAppData%\Facturio\data`), avec des permissions NTFS restreintes à votre compte utilisateur Windows.
- **Chiffrement de bout en bout au repos** : les montants, libellés, notes, identifiants bancaires/SMTP et justificatifs PDF sont chiffrés localement (AES-256-GCM strict avec dérivation Argon2id et effacement mémoire des secrets) et protégés par votre mot de passe (avec double authentification 2FA TOTP anti-rejeu, codes de secours PBKDF2 et clé de récupération hors-ligne en option).
- **Sauvegardes portables chiffrées** : export et restauration atomiques en archives chiffrées (`.facturio.enc`), avec sauvegardes automatiques configurables par compte et rappels via tâche Windows sans droits administrateur (nettoyée automatiquement à la désinstallation).
- **Aucune télémétrie** : l'application n'envoie aucune donnée personnelle ni statistique d'usage. Les seules requêtes réseau sortantes (HTTPS / TLS 1.2+) concernent :
  - la vérification des mises à jour sur GitHub Releases,
  - la synchronisation bancaire DSP2 (uniquement si vous connectez votre banque via Enable Banking),
  - l'actualisation optionnelle des cours boursiers/crypto,
  - l'envoi de vos bilans PDF par e-mail via votre propre serveur SMTP (uniquement si vous activez l'option).

---

© 2026 Valentin Parent
