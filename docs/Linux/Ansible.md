# Ansible
## Managing Ansible
### Collections
#### Install specific Version of a Collection
`ansible-galaxy collection install community.docker:==2.5.1 --force`



## Playbooks
### Disable Swap
```yaml
...
  tasks:
  - name: Disable swap for current session
    command: swapoff -a
    become: true
  - name: Disable swap permanently, persist reboots
    replace:
      path: /etc/fstab
      regexp: '^(\s*)([^#\n]+\s+)(\w+\s+)swap(\s+.*)$'
      replace: '#\1\2\3swap\4'
      backup: yes
```



### Multiline append
```yaml
...
  tasks:
  - name: Prevent multipath daemon from adding additional block devices created by longhorn
	blockinfile:
	path: /etc/multipath.conf
	block: |
	  blacklist {
	      devnode "^sd[a-z0-9]+"
	  }
```

**Output**

The Playbook above appends block in file `/etc/multipath.conf` like this:
```text
...
# BEGIN ANSIBLE MANAGED BLOCK  
blacklist {  
    devnode "^sd[a-z0-9]+"  
}  
# END ANSIBLE MANAGED BLOCK
```