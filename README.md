Role Name
=========

Role to deploy Vector on a Linux host.

Requirements
------------

Ansible version >= 2.17
Python >= 3.7

Role Variables
--------------

| Name | Value | 
| ----------- | ----------- |
| vector_url    | https://github.com/vectordotdev/vector/releases/download/v0.33.1/vector-0.33.1-1.x86_64.rpm    | 
| vector_config_dir    | /etc/vector    | 
| data_dir  | /var/lib/vector |
| endpoints (Clickhouse node) | http://89.169.157.251:8123 |


Dependencies
------------

No dependencies

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:
```
    - name: Install Vector
      hosts: vector
      roles:
         - vector
      tags: vector
```
License
-------

BSD

Author Information
------------------

Vera Kolenikova
