# ansible-samba-users

> **FR** : Déployer et mettre à jour un serveur de fichiers Samba, et créer ses utilisateurs et groupes, avec un seul playbook Ansible.
> **EN**: Deploy and update a Samba file server, and create its users and groups, with a single Ansible playbook.

## Contexte et problème

Installer Samba, créer chaque utilisateur Linux, son compte Samba, son mot de passe et son groupe à la main prenait du temps et provoquait des oublis. Il fallait aussi pouvoir mettre Samba à jour facilement.

## Solution

- Un rôle **samba** installe ou met à jour Samba, crée les dossiers partagés et génère `smb.conf` depuis un template Jinja2 (vérifié par `testparm` avant d’être appliqué).
- Un rôle **samba_users** lit la liste `users.yml` et crée, pour chaque personne, son groupe, son utilisateur Linux et son compte Samba.
- Les mots de passe sont stockés dans un fichier chiffré avec **Ansible Vault**, jamais en clair.
- Un **handler** redémarre `smbd` seulement si la configuration a changé.

## Architecture

```mermaid
flowchart LR
    A[Poste admin<br>ansible-playbook] -->|SSH| S[Serveur Samba]
    V[vault.yml chiffré] --> A
    U[users.yml] --> A
    S --> P1[/srv/samba/comptabilite/]
    S --> P2[/srv/samba/technique/]
    C[Postes Windows] -->|SMB 445| S
```

## Prérequis

- Ansible 2.14 ou plus sur le poste d’administration
- Un serveur Debian ou Ubuntu accessible en SSH, avec un compte sudo

## Utilisation

```bash
git clone https://github.com/landyh-devops/ansible-samba-users.git
cd ansible-samba-users
cp inventory.example.ini inventory.ini                         # adapter l'adresse du serveur
cp group_vars/all/vault.example.yml group_vars/all/vault.yml   # mettre les vrais mots de passe
ansible-vault encrypt group_vars/all/vault.yml                 # chiffrer le fichier
ansible-playbook site.yml --ask-vault-pass
```

Pour ajouter un utilisateur : l’ajouter dans `users.yml`, son mot de passe dans le vault (`ansible-vault edit group_vars/all/vault.yml`), puis relancer le playbook.

### Idempotence

Relancer le playbook une deuxième fois ne change rien : le récapitulatif affiche `changed=0`. Les mots de passe ne sont définis qu’à la création des comptes.

## Résultat et ce que j’ai appris

- Un nouveau serveur ou un nouvel utilisateur se configure en une commande, toujours de la même façon.
- `no_log: true` évite d’afficher les mots de passe dans la sortie d’Ansible.
- `validate: testparm` empêche de déployer une configuration Samba invalide.

## Pistes d’amélioration

- Gérer la suppression des utilisateurs qui ne sont plus dans la liste.
- Ajouter des tests avec Molecule.
- Relier Samba à un annuaire (LDAP ou Active Directory).
