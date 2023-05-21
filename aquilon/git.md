# Configure the Git repository for the Template King

- Login as the `aquilon` user:
```bash
# As 'root' user
su -l aquilon
```

- Define some parameters again, in case they have not persisted from earlier:
```bash
# As 'aquilon' user
domain_name="example.net"
```

## Configure Git for the `aquilon` User

- Configure settings for the Aquilon Broker:
```bash
# As 'aquilon' user
git config --global user.name "Aquilon Broker"
git config --global user.email "aquilon@${domain_name}"
git config --global color.ui "auto"
git config --global core.editor "vim"
git config --global alias.st "status"
git config --global alias.br "branch"
git config --global alias.cm "commit"
git config --global alias.co "checkout"
```

- Initialise a bare git repository for the template king:
```bash
# As 'aquilon' user
git init --bare /var/quattor/template-king
cd /tmp
git clone /var/quattor/template-king
cd template-king
git checkout -b prod
echo "Aquilon templates master repository" > README.md
git add README.md
git commit -am 'README added'
git push --set-upstream origin HEAD
```

- By default, the Aquilon broker uses `trash` branch to take a snapshot of a domain before deleting it. To use this feature (enabled by default), `trash` branch will need to be manually created as part of initial Git set up:
```bash
# As 'aquilon' user
git push origin prod:trash
```

- The Git daemon should already be configured and running, test that all is correct with the following command:
```bash
# As 'aquilon' user
# The following command must return something other than an error...
git ls-remote /var/quattor/template-king
```

- Return to the `root` user:
```bash
# Logout to return to the 'root' user
exit
```