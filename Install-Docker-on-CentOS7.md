### Install Docker on CentOS7

- yum install nano
- nano CentOS-Base.repo
- edit `enabled=0` to `enabled=1`
- yum clean all
- sudo yum install -y yum-utils   device-mapper-persistent-data   lvm2
- sudo yum-config-manager     --add-repo     https://download.docker.com/linux/centos/docker-ce.repo
- yum install docker-ce
- service docker start
