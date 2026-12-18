# Facturio

Application de bureau Windows pour gérer son budget, ses charges fixes, ses justificatifs PDF et son patrimoine **100 % en local**, sans cloud ni abonnement.

## Téléchargement et installation

1. Rendez-vous sur la page de la [dernière version disponible](https://github.com/FocheFR/facturio-releases/releases/latest).
2. Dans la section **Assets**, téléchargez le fichier `Facturio-Setup-X.Y.Z.exe`.
3. Double-cliquez sur l'installeur et suivez l'assistant (**Suivant → Installer**).
   - Aucun droit administrateur n'est requis : Facturio s'installe dans votre session utilisateur (`%LocalAppData%\Facturio`).
   - Des raccourcis sont créés sur le Bureau et dans le Menu Démarrer.

## Avertissement Windows SmartScreen au premier lancement

Facturio étant un logiciel indépendant distribué gratuitement sans certificat commercial payant de signature de code, Windows affiche un écran bleu **« Windows a protégé votre ordinateur »** lors du premier lancement de l'installeur :

1. Cliquez sur **Informations complémentaires**.
2. Cliquez sur **Exécuter quand même**.

### Vérifier l'intégrité du fichier (optionnel)

Chaque version est accompagnée d'un fichier `SHA256SUMS.txt`. Vous pouvez vérifier l'empreinte du fichier téléchargé dans PowerShell avant de le lancer :

```powershell
Get-FileHash .\Facturio-Setup-1.4.4.exe -Algorithm SHA256
```

L'empreinte affichée doit correspondre exactement à celle indiquée dans `SHA256SUMS.txt`.

## Mises à jour

Facturio vérifie automatiquement la disponibilité de nouvelles versions dans l'onglet **Mises à jour** de l'application :

- Si une mise à jour est disponible, cliquez simplement sur **Télécharger et installer la mise à jour**.
- L'empreinte SHA-256 est vérifiée automatiquement avant l'installation.
- **Vos données locales ne sont jamais effacées** lors d'une mise à jour.

## Confidentialité et données locales

- **100 % local** : votre base de données, vos comptes et vos justificatifs PDF restent uniquement sur votre ordinateur (`%LocalAppData%\Facturio\data`).
- **Chiffrement** : les montants, libellés et documents sensibles sont chiffrés localement (AES-256-GCM / Argon2id) et protégés par votre mot de passe (et la double authentification 2FA en option).
- **Aucune télémétrie** : l'application n'envoie aucune donnée personnelle ni statistique d'usage. Les seules requêtes réseau sortantes concernent la vérification des mises à jour, l'actualisation optionnelle des cours boursiers/crypto et la synchronisation bancaire si vous la configurez.

---

© 2026 Valentin Parent
