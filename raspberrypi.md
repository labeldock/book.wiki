### docker gitlab
untested
```
sudo docker run \
  --detach \
  --hostname gitlab.link \
  --env GITLAB_OMNIBUS_CONFIG="gitlab_rails['lfs_enabled'] = true; gitlab_rails['gitlab_shell_ssh_port'] = 222" \
  --publish 443:443 --publish 80:80 --publish 222:222 \
  --privileged \
  --name gitlab-ce \
  --volume $GITLAB_HOME/config:/etc/gitlab:Z \
  --volume $GITLAB_HOME/logs:/var/log/gitlab:Z \
  --volume $GITLAB_HOME/data:/var/opt/gitlab:Z \
  yrzr/gitlab-ce-arm64v8:latest
```