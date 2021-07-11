### docker gitlab
untested
```
sudo docker run \
  --detach \
  --hostname localhost \
  --env GITLAB_OMNIBUS_CONFIG="gitlab_rails['lfs_enabled'] = true; gitlab_rails['gitlab_shell_ssh_port'] = 222" \
  --publish 443:443 --publish 222:222 --publish 80:80 \
  --memory 3000m
  --privileged \
  --name gitlab \
  --volume ~/gitlab/config:/etc/gitlab:Z \
  --volume ~/gitlab/logs:/var/log/gitlab:Z \
  --volume ~/gitlab/data:/var/opt/gitlab:Z \
  yrzr/gitlab-ce-arm64v8:latest

  # --restart always \
```