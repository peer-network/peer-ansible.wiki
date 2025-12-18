This is the current (17.12.2025) directory structure for Peer ansible.

## Full directory structure:
```
└── peer-ansible
    ├── group_vars  
    ├── host_vars <= peer-prod-database.yml (vault with keys)
    ├── inventory
    ├── playbooks
    ├── roles
    │   ├── apache2
    │   │   ├── handlers
    │   │   ├── tasks
    │   │   └── templates
    │   ├── apache2_cert_update
    │   │   ├── handlers
    │   │   ├── tasks
    │   │   └── templates
    │   ├── backend
    │   │   ├── handlers
    │   │   ├── meta
    │   │   └── tasks
    │   ├── common
    │   │   └── tasks
    │   ├── database
    │   │   ├── handlers
    │   │   ├── meta
    │   │   └── tasks
    │   ├── frontend
    │   │   ├── handlers
    │   │   ├── meta
    │   │   ├── tasks
    │   │   └── templates
    │   ├── nginx
    │   │   ├── handlers
    │   │   ├── tasks
    │   │   ├── templates
    │   │   └── vars
    │   ├── nginx_cert_update
    │   │   ├── handlers
    │   │   ├── tasks
    │   │   └── templates
    │   ├── php83
    │   │   ├── handlers
    │   │   └── tasks
    │   ├── postgress
    │   │   ├── handlers
    │   │   └── tasks
    │   ├── rust_and_cargo
    │   │   ├── handlers
    │   │   └── tasks
    │   ├── user_add
    │   │   └── handlers
    │   ├── website
    │   │   ├── meta
    │   │   └── tasks
    │   └── www_permissions
    │       └── tasks
    ├── scripts
    └── templates
```

There is a dependence with some of the roles.

### The logic for the playbooks, each VM/Server has it's own playbook 

**Host_install_nginx_proxy_config.yml**
**Install_backend.yml**
**Install_database.yml**
**Install_frontend.yml**
**Install_website.yml**

### The independent playbooks
**make_rotate_ssh_keys.yml**
**Nginx_cert_apply.yml**
**Prox_Security_groups.yml**
**test-all-vms.yml**

## They call on the roles:
These roles call the rest of the roles to install and configure the other roles.
**backend **
**frontend**
**website **
**database **


Thre are 2 pairs of roles for Apache2 and nginx 
Base install (Application and basic configs)
Update/cert  (Apply the SSL certs and final configs)

## Roles:
```│   ├── nginx
   │   ├── nginx_cert_update
|   ├── apache2
   │   ├── apache2_cert_update```





