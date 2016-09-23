# Welcome to the Vagrant_Docker_Enterprise wiki!

Will have to improve this page, but to get started (after running vagrant up) open your browser and go to http://192.168.33.101:8282. 

This will get you to VMware Admiral, a container host management platform. From there, you can add the worker node(s) (format: http://192.168.33.10[3 or 4]:2375) as well as the private docker registry (harbor node). To add the registry node (harbor) (under Admiral -> Templates -> Manage Registries) enter "http://harbor.local:80" in IP/ Hostname (don´t forget to provide the credentials, they default to admin/Harbor12345).

For details see the user guides on VMware Harbor (https://github.com/vmware/harbor/blob/master/docs/user_guide.md) and VMware Admiral (https://github.com/vmware/admiral#getting-started)
