## Packages
### RPMs
Nightly GlusterD-2.0 RPMs are being built for EL7 in [centos-ci][1] and are available for download from the [artifacts server][2]. RPMs are being built off the master branch only for now.

The RPMs are also available as a YUM repository for EL7. A [repofile][3] is available to easily add the repo to your system.
```sh
wget http://artifacts.ci.centos.org/gluster/gd2-nightly/gd2-master.repo -O /etc/yum.repos.d/gd2-master.repo
yum install glusterd2
```

[1]: https://ci.centos.org/view/Gluster/job/gluster_gd2-nightly-rpms/
[2]: http://artifacts.ci.centos.org/gluster/gd2-nightly/