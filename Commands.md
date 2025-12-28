# Available Commands
```
sshm list [--filter "expr"]
sshm create
sshm edit
sshm delete
sshm connect (c) <name> [overrides...]
sshm tag add <name> <tag1,tag2,...>
sshm tag del <name> <tag1,tag2,...>
sshm tui
sshm help

-> only "sshm" without arg launch the interactive TUI system
```
- `connect [overrides...]` accepts SSH options like `-i key`, `-J jump`, `-L local:remote`, etc., to override host settings for the session.
- `list --filter` supports filtering hosts by matching name, IP, username, or tags using wildcards.


# Example


```bash
$ sshm create
Name: dev-server
IP: 10.0.0.5
Port: 22
Username: ubuntu
Tags (comma separated): dev,test

$ sshm tag add dev-server staging
Added tag 'staging' to dev-server

$ sshm tag del dev-server test
Removed tag 'test' from dev-server

$ sshm list --filter "dev*"
dev-server => ubuntu@10.0.0.5:22 [dev, staging]

$ sshm c dev-server -i ~/.ssh/custom_key -J jump-host -L 8080:localhost:80
# ssh to ubuntu@10.0.0.5 -p 22 with specified overrides

$ sshm tui
# opens the TUI interface for interactive host management

# Avec l’alias
$ sshm add-identity web-1
# Ou avec une clé précise
$ sshm add-identity web-1 --pub ~/.ssh/id_ed25519.pub
# Sans alias (menu)
$ sshm add-identity --pub ~/.ssh/id_rsa.pub
```