## Installing Domain Controller ##

1. Use sconfig to:
    - change hostname
    - change ip to static
    - chance dns server to own ip

```shell 
Install-WindowFeature AD-Domain-Services -IncludeManagementTools
```