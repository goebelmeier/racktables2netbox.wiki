Since there are relations between NetBox models, the migration must follow a strict order. I try to structure the order here using a hierarchy. 


## DCIM
* TenantGroup
* Tenant
* Region
* Site
* RackGroup
* RackRole
* Rack
* Manufacturer
* Platform
* DeviceRole
* DeviceType
* Devices
    * PDUs
    * Console Servers
    * any other devices
* more to come

## IPAM