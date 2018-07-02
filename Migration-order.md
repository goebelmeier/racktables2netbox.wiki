Since there are relations between NetBox models, the migration must follow a strict order. I try to structure the order here using a hierarchy. 

A graphical representation of the whole model could be found [here](https://github.com/goebelmeier/racktables2netbox/blob/master/netbox-2.3.4-model.png)

![NetBox Model](https://github.com/goebelmeier/racktables2netbox/blob/master/netbox-2.3.4-model.png)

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
* Device
    * PDU
    * Console Server
    * any other device
* PowerConnection
* ConsoleConnection
* Interface

## IPAM
* IPAddress
* VLAN
* Prefix
* Aggregate

## Virtualization
* ClusterGroup
* Cluster
* VirtualMachine

## Circuits
* Provider
* Circuit
* CircuitTermination