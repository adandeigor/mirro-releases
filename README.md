# Mirro

Simulateur d'écrans de téléphone pour Linux (Ubuntu, Fedora et autres), par HustlerLabs.

Ce dépôt ne contient que les versions publiées de Mirro. Télécharge la dernière dans **[Releases](https://github.com/adandeigor/mirro-releases/releases/latest)** :

- **Fedora** : `Mirro-…x86_64.rpm`, puis `sudo dnf install ./Mirro-*.x86_64.rpm`
- **Ubuntu / Debian** : `Mirro_…_amd64.deb`, puis `sudo apt install ./Mirro_*_amd64.deb`
- **Autres distributions** : `Mirro_…_amd64.AppImage`, puis `chmod +x Mirro_*.AppImage && ./Mirro_*.AppImage`

Une fois installé, Mirro se met à jour tout seul : il cherche les nouvelles versions au démarrage, vérifie leur signature et les installe.

Pour que ton téléphone ouvre la page avec le QR code, le port 7421 doit être ouvert sur le PC. Sur Fedora : `sudo firewall-cmd --permanent --add-port=7421/tcp && sudo firewall-cmd --reload`.
