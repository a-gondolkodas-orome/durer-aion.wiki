As the durer-aion repository is now public, any development related to the current year's competition (mostly the games for the current year), should be done on the other, private repository. To keep the private repository up to date with the public updates, every time there is a push on the main branch, or any branch wich starts with "sync-" the `.github/workflows/sync.yaml` script syncs the private repository. For this it uses a personal access token, stored in repository secrets.
The script clones the public repository, and add the private repo as remote, and pushes authenticating with the personal access token.

## Troubleshooting
If the script fails, here are some probale causes.
- The access token expired
- There was a push on the private repo, which causes a merge conflict
