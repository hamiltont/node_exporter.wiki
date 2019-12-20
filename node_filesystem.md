Linux: Ignores multiple mountpoints and filesystem types by default. Specifically, `^/(dev|proc|sys|var/lib/docker/` and `^(autofs|binfmt_misc|bpf|cgroup2?|configfs|debugfs|devpts|devtmpfs|fusectl|hugetlbfs|iso9660|mqueue|nsfs|overlay|proc|procfs|pstore|rpc_pipefs|securityfs|selinuxfs|squashfs|sysfs|tracefs)$`

node_filesystem_size_bytes (gauge)
  Filesystem size in bytes

