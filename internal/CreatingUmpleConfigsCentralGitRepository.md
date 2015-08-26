# Making the umple\_configs central git repository

The following commands were run on the cruise server to create a Git repository to hold all configurations for the server.  This project will help ensure we do not lose valuable configurations should we need to migrate to another server

```
cd /h/ralph/repositories
mkdir umple_configs.git
cd umple_configs
git init --bare
```