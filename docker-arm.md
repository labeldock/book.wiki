### docker gitlab
untested
```
sudo docker run \
  --detach \
  --hostname localhost \
  # --restart always \
  --env GITLAB_OMNIBUS_CONFIG="gitlab_rails['lfs_enabled'] = true; gitlab_rails['gitlab_shell_ssh_port'] = 222" \
  --publish 443:443 --publish 80:80 --publish 222:222 \
  --privileged \
  --name gitlab-ce \
  --volume ~/gitlab/config:/etc/gitlab:Z \
  --volume ~/gitlab/logs:/var/log/gitlab:Z \
  --volume ~/gitlab/data:/var/opt/gitlab:Z \
  yrzr/gitlab-ce-arm64v8:latest
```


```
sudo docker run \
  --detach \
  --hostname gitlab.link \
  --publish 443:443 --publish 80:80 --publish 222:222 \
  --env GITLAB_OMNIBUS_CONFIG="gitlab_rails['lfs_enabled'] = true; gitlab_rails['gitlab_shell_ssh_port'] = 222" \
  --name gitlab \
  --volume ~/gitlab/config:/etc/gitlab:Z \
  --volume ~/gitlab/logs:/var/log/gitlab:Z \
  --volume ~/gitlab/data:/var/opt/gitlab:Z \
  gitlab/gitlab-ce:latest
```