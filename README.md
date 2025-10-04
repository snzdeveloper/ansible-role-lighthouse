Role Name
=========

Deploy [LightHouse](https://youtu.be/ymlrNlaHzIY?t=929) using ansible.

Requirements
------------

- Ansible >= 2.8 (It might work on previous versions, but we cannot guarantee it)

Role Variables
--------------
```yml
 - lighthouse_home_dir: "/usr/share/nginx/html/lighthouse"
 - nginx_config_dir: "/etc/nginx"
```

Dependencies
------------

No dependancies

Example Playbook
----------------

Sample playbook ilustrates use case to install lighthouse

```yml
- name: Install lighthouse
  hosts: lighthouse
  roles:
    - lighthouse
```

License
-------

EDU  

Author Information  
------------------  

Snzdeveloper inc. ltd. Gmbh holding

