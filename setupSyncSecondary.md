# How TO SwitchOver & SwitchBack

### 1. Stop app frontend, if needed.

### 2. On Primary Clean Shutdown Postgres with fast/smart

  i.e:
  ```
  /usr/pgsql-9.4/bin/pg_ctl -m fast -D /home/despegar/postgres stop
  ```
  OR you can use service/systectl

> Note: The server remain stopped until the new setup.

### 3. On Secondary, verify replication status

  ```
  $ psql postgres -c "select pg_is_in_recovery();" (result is "t")
  ```

### 2. On Secondary create the promote file (is an empty file)

  ```
  $ touch /tmp/promotedb
  ```

### 3. Check again

  ```
  $ psql postgres -c "select pg_is_in_recovery();" (result is "t")
  ```
### 4. Check Logs

  ```
  2014-12-29 00:16:04 PST-26344-- [host=] LOG:  trigger file found: /tmp/primary_down.txt
  2014-12-29 00:16:04 PST-26344-- [host=] LOG:  redo done at 2/A0000028|
  2014-12-29 00:16:04 PST-26344-- [host=] LOG:  selected new timeline ID: 14
  2014-12-29 00:16:04 PST-26344-- [host=] LOG:  restored log file "0000000D.history" from archive
  2014-12-29 00:16:04 PST-26344-- [host=] LOG:  archive recovery complete
  2014-12-29 00:16:04 PST-26342-- [host=] LOG:  database system is ready to accept connections
  2014-12-29 00:16:04 PST-31874-- [host=] LOG:  autovacuum launcher started
  ```

> Note: Standby has been promoted as master and a new timeline followed which you can notice in logs.
> Note*: The server is ready to receive connection as primary

## Set old Primary as New Secondary

1. The server was stopped, so with the server stopped..

  * Add the entry `hot_standby = on` in _{$PG_DATADIR}/postgresql.conf_
  * In the datadir, create a file called _recovery.conf_
    ```
    # Note that recovery.conf must be in $PGDATA directory.
    # It should NOT be located in the same directory as postgresql.conf
    # Recovery from last timeline on promoted old slave
    recovery_target_timeline = 'latest'

    # Specifies whether to start the server as a standby. In streaming replication,
    # this parameter must to be set to on.
    standby_mode          = 'on'

    # Specifies a connection string which is used for the standby server to connect
    # with the primary.
    primary_conninfo      = 'host="hostname" port=5432 user=replication password=password'

    # Specifies a trigger file whose presence should cause streaming replication to
    # end (i.e., failover).
    trigger_file = '/tmp/promotedb'

    # Specifies a command to load archive segments from the WAL archive. If
    # wal_keep_segments is a high enough number to retain the WAL segments
    # required for the standby server, this may not be necessary. But
    # a large workload can cause segments to be recycled before the standby
    # is fully synchronized, requiring you to start again from a new base backup.
    #restore_command = 'cp /path_to/archive/%f "%p"'
    ```
    > Note: The important variable is _recovery_target_timeline_ that flush the old timeline and get the new from the primary.

2. Start Postgres server

    In Logs:
    ```
    2014-12-29 00:21:17 PST-32315-- [host=] LOG:  database system was shut down at 2014-12-29 00:12:23 PST
    2014-12-29 00:21:17 PST-32315-- [host=] LOG:  restored log file "0000000E.history" from archive
    2014-12-29 00:21:17 PST-32315-- [host=] LOG:  entering standby mode
    2014-12-29 00:21:17 PST-32315-- [host=] LOG:  restored log file "0000000D00000002000000A0" from archive
    2014-12-29 00:21:17 PST-32315-- [host=] LOG:  restored log file "0000000D.history" from archive
    2014-12-29 00:21:17 PST-32315-- [host=] LOG:  consistent recovery state reached at 2/A0000090
    2014-12-29 00:21:17 PST-32315-- [host=] LOG:  record with zero length at 2/A0000090
    2014-12-29 00:21:17 PST-32310-- [host=] LOG:  database system is ready to accept read only connections
    2014-12-29 00:21:17 PST-32325-- [host=] LOG:  started streaming WAL from primary at 2/A0000000 on timeline 14
    ```

3. Verify the new Standby status.

  ```
  psql -p 5432 -c "select pg_is_in_recovery();"
    pg_is_in_recovery
   -------------------
    t
   (1 row)
  ```
