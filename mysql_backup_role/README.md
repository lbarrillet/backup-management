# Rôle Ansible : `mysql_backup`

Automatise la sauvegarde quotidienne de toutes les bases MySQL/MariaDB d'une
instance, avec un fichier `.sql.gz` par base et une purge automatique.

## Ce que fait le rôle

Chaque étape est isolée dans son propre fichier de tasks (facilite la
maintenance) et taguée pour pouvoir être rejouée indépendamment :

| Étape | Fichier | Tags |
|---|---|---|
| 1. Installer PyMySQL | `tasks/01_install_pymysql.yml` | `install`, `pymysql` |
| 2. Créer le user MySQL de backup | `tasks/02_create_user.yml` | `user`, `mysql` |
| 3. Déployer le script de dump | `tasks/03_deploy_script.yml` | `script`, `backup` |
| 4. Service + timer systemd (2h) | `tasks/04_systemd.yml` | `systemd`, `timer` |

## Prérequis

- Collection `community.mysql` :
  ```
  ansible-galaxy collection install community.mysql
  ```
- Un accès admin MySQL depuis le host cible pour créer le user (par défaut
  via le socket Unix local, cf. `mysql_admin_login_unix_socket`).

## Mise en place

1. Copier `group_vars/all/vault.yml.example`, chiffrer avec Ansible Vault :
   ```
   ansible-vault create group_vars/all/vault.yml
   ```
   Contenu :
   ```yaml
   vault_mysql_backup_password: "VotreMotDePasseSecurise!"
   ```

2. Adapter les variables si besoin (voir `defaults/main.yml`), notamment :
   - `mysql_backup_retention_days`
   - `mysql_backup_hour` / `mysql_backup_minute`
   - `mysql_backup_dir`
   - `mysql_backup_exclude_databases`

3. Lancer le playbook (voir `example_mysql_backup.yml`) :
   ```
   ansible-playbook -i hosts mysql_backup.yml --ask-vault-pass
   ```

## Rejouer une seule étape

```
ansible-playbook -i hosts site.yml --ask-vault-pass --tags user
ansible-playbook -i hosts site.yml --ask-vault-pass --tags systemd
```

## Sécurité

- Le mot de passe MySQL n'est **jamais** passé en argument de commande
  (invisible via `ps aux`) : il est stocké dans `/etc/mysql/backup.cnf`
  (mode `0600`, root:root) et lu via `--defaults-extra-file`.
- Le user de backup n'a que les droits nécessaires à un dump cohérent
  (`SELECT, LOCK TABLES, SHOW VIEW, EVENT, TRIGGER`), pas
  de `GRANT ALL`.

## Sauvegardes

- Une base = un fichier `NOMDB_YYYYMMDD_HHMMSS.sql.gz`.
- `mysqldump` est lancé avec `--single-transaction --routines --triggers
  --events` (cohérence InnoDB sans lock long, dump complet).
- Purge automatique des fichiers de plus de `mysql_backup_retention_days`
  jours à chaque exécution.
- Les bases `information_schema`, `performance_schema`, `sys` sont exclues
  par défaut (`mysql_backup_exclude_databases`).

## Supervision

Les logs du script sont envoyés à journald via le service systemd :
```
journalctl -u mysql-backup.service
journalctl -u mysql-backup.service --since today
```
Vérifier le timer :
```
systemctl list-timers mysql-backup.timer
```

