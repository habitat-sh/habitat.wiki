The 'hab bldr job promote' command can be used for bulk promotion of group packages.

Note: You _MUST_ update to hab 0.39.1 or later in order to properly use the promote command.

The best way to run the promote is to use the new '--interactive' flag to check the list of successful builds, and weed out any packages that should not be promoted.

Make sure to set your preferred EDITOR before issuing the commands, eg:

```
export EDITOR=vi
hab bldr job promote -i <GROUP ID> <CHANNEL>
```

After exiting the editor, you will be prompted one more time for whether you want to promote the package list.  If you want, you can include a '--verbose' flag in the command above, and you will be shown the final list of promotable packages before the prompt.