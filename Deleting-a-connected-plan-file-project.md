If someone wishes to delete a connected plan file (note - this will not delete any packages built with that plan file)from an origin, we need to delete the project that plan file is associated with. Currently the only way to do this is directly in the database.

SSH into the builder_datastore node

Switch to the hab user
```
$ sudo su - hab
```

Find the location of the currently running postgresql package with

```
$ hab pkg path core/postgresql
```

This will return something along the lines of 

```
/hab/pkgs/core/postgresql/9.6.1/20170514001355
```

First, we need to find out what shard the origin that contains the plan file is on.  Run this command (substituting in the appropriate version and timestamp for postgresql):

```
$ sudo su - hab
for i in {0..127}; do
     /hab/pkgs/core/postgresql/9.6.1/20170514001355/bin/psql \
        -d builder_originsrv \
        -c "SELECT 'shard_${i}' as shard, name FROM shard_${i}.origins;"; done

```

You will see output similar to this:

```

   shard   |           name
-----------+--------------------------
 shard_101 | rkgade
 shard_101 | alonbecker
 shard_101 | fukuiretu
 shard_101 | stuartpreston
 shard_101 | fastrobot
 shard_101 | pigpen01
 shard_101 | priyanka02031991
 shard_101 | cyborg
 shard_101 | learnchef
 shard_101 | josh-barker
 shard_101 | new_manish_origin
 shard_101 | danbosscher
 shard_101 | transmission
 shard_101 | pfinnega
 shard_101 | nk009
 shard_101 | toshiro
 shard_101 | walnutti
 shard_101 | rally2018-national-parks
 shard_101 | kokon
 shard_101 | pennacook
 shard_101 | cerny-cc
 shard_101 | john_mikkola_0117
 shard_101 | build-my-origin
 shard_101 | cheflearn
(24 rows)

   shard   |       name
-----------+------------------
 shard_102 | jdunn
 shard_102 | lanzafame
 shard_102 | joshbrand
 shard_102 | haribook
 shard_102 | juanbandito
 shard_102 | datapunks
 shard_102 | mengesb
 shard_102 | habitat-mkuthyar
 shard_102 | ptc
 shard_102 | gekitsuu
(10 rows)
```

This is a list of origins and the shards they reside on.  Look for the origin that contains the plan file you need to delete (I usually just search in the output for the origin I want) - note the shard number (i.e. the "ptc" origin is on shard_102).

Run this command (substituting in the appropriate version and timestamp) to enter psql

```
$ /hab/pkgs/core/postgresql/9.6.1/20170514001355/bin/psql postgres
```

Now switch to the builder_originsrv database with

```
postgres=# /c builder_originsrv
```

Now set the shard number of the origin you need:
```
postgres=# SET SEARCH_PATH TO shard_<number>;
```

Now run this command to see all projects associated with that origin on this shard:
```
postgres=# SELECT * FROM origin_projects where origin_name='origin_name';
```

Now look for the project that you need to delete - I always note the id in that entry in the database, then (once you are sure it is the correct project), go ahead and delete it with:

```
postgres=# DELETE FROM origin_projects where id = project_id
```

