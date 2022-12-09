If you're worried about memory, we recommend upgrading your loom via the optional update shipped with v1.12 of the runtime that increases the standard 2GB to 4GB. If you're using a DigitalOcean droplet to host your ship and you increase your loom, you'll have to allocate more memory there as well.

You might be wondering about the stability of your data during migration. While we plan to back everything up, you can always back up your data on your own. 

The most reliable backup method requires some knowledge of the command line. First, you'll need to shut down your ship. 

Next, you'll need to copy your pier to an archive, just to be safe:

```bash
cp -r sampel-palnet sampel-archive
```

Then, run:

```
./urbit --loom 32 -X /gx/lens/export-all/noun -Y /archive sampel-archive
```

and copy the resulting .jam file wherever you save sensitive backups. You can safely delete the duplicate pier.

You can also use %peat, [a backup utility](https://urbit.org/applications/~magped-magped-rabsef-bicrym/peat) developed by Quartus. While this solution is more user-friendly, we can't guarantee the persistence of your data. This app isn't associated with Tlon and is downloaded at your own risk.