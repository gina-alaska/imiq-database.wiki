**On the imiq database server imiqdb, the crontab is running under the root user:**

`# Chef Name: disk-usage`

`MAILTO="alert@gina.alaska.edu"`

`12 7 * * * /usr/local/bin/disk-usage.sh`

`# Chef Name: inode-usage`

`MAILTO="alert@gina.alaska.edu"`

`13 7 * * * /usr/local/bin/inode-usage.sh`

`# Chef Name: update-data-task`

`MAILTO="alert@gina.alaska.edu"`

`30 0 1 * * /usr/local/bin/update-data-task.sh`

**The crontab running under the postgres user:**

`# Chef Name: globals-db-backup-task`

`MAILTO="alert@gina.alaska.edu"`

``1 8 * * 0 pg_dumpall --globals-only -f /mnt/gvolimiqdb_backup/globals-auto-backup-$(date '+\%Y\%m\%d').sql && gzip /mnt/gvolimiqdb_backup/globals-auto-backup-$(date '+\%Y\%m\%d').sql``

``# Chef Name: postgres-db-backup-task``

``MAILTO="alert@gina.alaska.edu"``

``1 8 * * 6 pg_dump -d postgres -f /mnt/gvolimiqdb_backup/postgres-auto-backup-$(date '+\%Y\%m\%d').sql -F p  && gzip /mnt/gvolimiqdb_backup/postgres-auto-backup-$(date '+\%Y\%m\%d').sql``

``# Chef Name: imiq_map_production-db-backup-task``

``MAILTO="alert@gina.alaska.edu"``

``1 8 * * 6 pg_dump -d imiq_map_production -f /mnt/gvolimiqdb_backup/imiq_map_production-auto-backup-$(date '+\%Y\%m\%d').sql -F p  && gzip /mnt/gvolimiqdb_backup/imiq_map_production-auto-backup-$(date '+\%Y\%m\%d').sql``

``# Chef Name: globals-db-backup-cleanup-task``

``MAILTO="alert@gina.alaska.edu"``

``30 0 1 * * /usr/local/bin/cleanup-backups.py /mnt/gvolimiqdb_backup 12 globals-auto-backup-*``

``# Chef Name: postgres-db-backup-cleanup-task``

``MAILTO="alert@gina.alaska.edu"``

``30 0 1 * * /usr/local/bin/cleanup-backups.py /mnt/gvolimiqdb_backup 12 postgres-auto-backup-*``

``# Chef Name: imiq_map_production-db-backup-cleanup-task``

``MAILTO="alert@gina.alaska.edu"``

``30 0 1 * * /usr/local/bin/cleanup-backups.py /mnt/gvolimiqdb_backup 12 imiq_map_production-auto-backup-*``