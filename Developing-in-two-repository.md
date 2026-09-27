> ℹ️ The rule is README § [Competition secrecy](https://github.com/a-gondolkodas-orome/durer-aion/blob/main/README.md#competition-secrecy); how `sync.yml` works, the `PRIVATE_REPO_NAME` / `PRIVATE_PAT` secrets and setting up each year's repo are in DEPLOYMENT.md § [The year's private repo](https://github.com/a-gondolkodas-orome/durer-aion/blob/main/docs/DEPLOYMENT.md#the-years-private-repo).

As the durer-aion repository is now public, any development related to the current year's competition (mostly the games for the current year), should be done on the other, private repository. To keep the private repository up to date with the public updates, every time there is a push on any branch which starts with "sync-" the `.github/workflows/sync.yaml` script syncs the private repository. For this it uses a personal access token, stored in repository secrets.
The script clones the public repository, and add the private repo as remote, and pushes authenticating with the personal access token.

## Troubleshooting
If the script fails, here are some probale causes.
- The access token expired
- There was a push on the private repo, which causes a merge conflict
