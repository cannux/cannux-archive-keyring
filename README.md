<p align="center">
  <a href="https://cannux.ca/">
    <img src="https://cannux.ca/images/Tuque.svg" alt="Tuque, the Cannux mascot" width="96">
  </a>
</p>

<h1 align="center">cannux-archive-keyring</h1>

<p align="center">
  Public OpenPGP keys and apt sources used to verify Cannux packages and releases.<br>
  <a href="https://cannux.ca/">cannux.ca</a> ·
  <a href="https://github.com/cannux/cannux">Main repository</a> ·
  <a href="https://cannux.ca/fr/">Français</a>
</p>

> **Status: not started.** This repository is part of the [Cannux launch plan](https://github.com/cannux/cannux). Nothing here is ready to use yet.

## What it is

This package installs the Cannux archive signing keys into `/usr/share/keyrings/` and adds `/etc/apt/sources.list.d/cannux.sources`, so apt trusts packages from the Cannux repository and nothing else signed in its name.

**Only public keys belong here.** The private signing keys are kept offline on hardware tokens and are never committed to any repository.

## Using it

Key fingerprints will be published here, on [cannux.ca](https://cannux.ca/) and in the [main repository](https://github.com/cannux/cannux) so you can cross-check them. Planned for Phase 3 (keys) and Phase 6 (package).

## Contributing

Contributions are welcome. Please read the [contributing guide](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md) and the [security policy](https://github.com/cannux/.github/blob/main/SECURITY.md) and follow the [code of conduct](https://github.com/cannux/.github/blob/main/CODE_OF_CONDUCT.md). All commits must be signed.

## Licence

[GNU General Public License v3.0](LICENSE)

---

<details>
<summary><strong>Français</strong></summary>

<br>

**cannux-archive-keyring** : Clés OpenPGP publiques et sources apt servant à vérifier les paquets et les versions de Cannux.

> **État : pas encore commencé.** Ce dépôt fait partie du [plan de lancement de Cannux](https://github.com/cannux/cannux). Rien n'est encore prêt à utiliser.

#### Description

Ce paquet installe les clés de signature de l'archive Cannux dans `/usr/share/keyrings/` et ajoute `/etc/apt/sources.list.d/cannux.sources`, afin qu'apt fasse confiance aux paquets du dépôt Cannux et à rien d'autre signé en son nom.

**Seules les clés publiques ont leur place ici.** Les clés de signature privées sont conservées hors ligne sur des jetons matériels et ne sont jamais versées dans un dépôt.

#### Utilisation

Les empreintes des clés seront publiées ici, sur [cannux.ca](https://cannux.ca/fr/) et dans le [dépôt principal](https://github.com/cannux/cannux) pour que vous puissiez les comparer. Prévu à la phase 3 (clés) et à la phase 6 (paquet).

#### Contribuer

Les contributions sont les bienvenues. Veuillez lire le [guide de contribution](https://github.com/cannux/.github/blob/main/CONTRIBUTING.md) et la [politique de sécurité](https://github.com/cannux/.github/blob/main/SECURITY.md) et respecter le [code de conduite](https://github.com/cannux/.github/blob/main/CODE_OF_CONDUCT.md). Toutes les validations (commits) doivent être signées.

#### Licence

[Licence publique générale GNU v3.0](LICENSE)

</details>

<p align="center"><sub>Part of <a href="https://cannux.ca/">Cannux</a>, a community-run sovereign Canadian Linux distribution · Not affiliated with the Government of Canada</sub></p>
