This is a debugging node.

If you suspect a build group is stuck (symptoms: cannot kick off new builds of that packages), here's a way to check it via the DB.

Log into the 'builder_jobsrv' postgres instance.

```
set search_path to shard_0;
select * from groups order by created_at desc;
```

Now you should be able to hopefully spot what groups are in a 'Dispatching' state - if you see your package in the group list, then make a node of the owner_id and proceed to the next step.

```
select project_name, project_state, updated_at from group_projects where owner_id = '<owner id>'
```

This should give a list of the projects and their states.  If you see a project in a 'InProgress' state, that has not been updated in a while, then that is a suspect for where the stall is. 

You can unstick the pipeline by issuing a DELETE on that group, eg:

```
http DELETE https://bldr.habitat.sh/v1/depot/pkgs/schedule/<group id> Authorization:Bearer:${HAB_AUTH_TOKEN}
```

Note that the DELETE can only be issued if you have worker privilege in the auth token.

Also note that we will soon have a 'hab bldr job cancel' command in the cli to do the same thing more elegantly.