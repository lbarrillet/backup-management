# Rôle Ansible : `postgresql_backup`

Automatise la sauvegarde quotidienne de toutes les bases PostgreSQL d'une
instance, avec un fichier `.sql.gz` par base, une sauvegarde des objets
globaux (rôles, tablespaces) et une purge automatique.

## Ce que fait le rôle

Chaque étape est isolée dans son propre fichier de tasks (facilite la
maintenance) et taguée pour pouvoir être rejouée indépendamment :

| Étape | Fichier | Tags |
|---|---|---|
| 1. Installer psycopg2 | `tasks/01_install_psycopg2.yml` | `install`, `psycopg2` |
| 2. Créer le user PostgreSQL de backup | `tasks/02_create_user.yml` | `user`, `postgresql` |
| 3. Déployer le script de dump | `tasks/03_deploy_script.yml` | `script`, `backup` |
| 4. Service + timer systemd | `tasks/04_systemd.yml` | `systemd`, `timer` |

## Prérequis

- Collection `community.postgresql` :
  ```
  ansible-galaxy collection install community.postgresql
  ```
- PostgreSQL >= 14 sur les hôtes cibles (le rôle prédéfini `pg_read_all_data`
  utilisé pour donner un accès en lecture à toutes les bases n'existe qu'à
  partir de cette version). Pour une version antérieure, il faut adapter
  `tasks/02_create_user.yml` (ex : `GRANT` explicite base par base, ou
  `ALTER DEFAULT PRIVILEGES`).
- Un accès admin PostgreSQL depuis le host cible pour créer le user (par
  défaut via le socket Unix local, cf. `postgresql_admin_login_unix_socket`
- Le user de backup doit pouvoir s'authentifier (par mot de passe) sur toutes
  les bases

## Mise en place

1. Copier `group_vars/all/vault.yml.example`, chiffrer avec Ansible Vault :
   ```
   ansible-vault create group_vars/all/vault.yml
   ```
   Contenu :
   ```yaml
   vault_postgresql_backup_password: "VotreMotDePasseSecurise!"
   ```

2. Adapter les variables si besoin (voir `defaults/main.yml`), notamment :
   - `postgresql_backup_retention_days`
   - `postgresql_backup_hour` / `postgresql_backup_minute`
   - `postgresql_backup_dir`
   - `postgresql_backup_exclude_databases`
   - `postgresql_backup_dump_globals`

3. Lancer le playbook (voir `exemple_postgresql_backup.yml`) :
   ```
   ansible-playbook -i hosts exemple_postgresql_backup.yml --ask-vault-pass --extra-var hosts=postgresql_servers
   ```

## Rejouer une seule étape

```
ansible-playbook -i hosts exemple_postgresql_backup.yml --ask-vault-pass --tags user --extra-var hosts=postgresql_servers
ansible-playbook -i hosts exemple_postgresql_backup.yml --ask-vault-pass --tags systemd --extra-var hosts=postgresql_servers
```

## Sécurité

- Le mot de passe PostgreSQL n'est **jamais** passé en argument de commande
  (invisible via `ps aux`) : il est stocké dans un fichier `.pgpass` (mode
  `0600`, root:root, cf. `postgresql_backup_pgpass_path`) et lu
  automatiquement par `psql`/`pg_dump`/`pg_dumpall` via la variable
  d'environnement `PGPASSFILE`.
- Le user de backup n'a que le rôle `pg_read_all_data` (lecture de toutes
  les tables/vues/séquences), pas de `SUPERUSER`, `CREATEDB` ni
  `CREATEROLE`.

## Sauvegardes

- Une base = un fichier `NOMDB_YYYYMMDD_HHMMSS.sql.gz`.
- `pg_dump` est lancé avec `--no-owner` (dump portable, réutilisable même
  si le user propriétaire diffère à la restauration).
- Un fichier `globals_YYYYMMDD_HHMMSS.sql.gz` (via `pg_dumpall
  --globals-only`) sauvegarde les rôles et tablespaces, non couverts par un
  dump base par base (désactivable via `postgresql_backup_dump_globals`).
- Purge automatique des fichiers de plus de `postgresql_backup_retention_days`
  jours à chaque exécution.
- Les bases `template0`, `template1` sont exclues par défaut
  (`postgresql_backup_exclude_databases`).

## Supervision

Les logs du script sont envoyés à journald via le service systemd :
```
journalctl -u postgresql-backup.service
journalctl -u postgresql-backup.service --since today
```
Vérifier le timer :
```
systemctl list-timers postgresql-backup.timer
```
