# MicroWaveDeviceGatekeeper Specification

### Diagrams  
- [Collection of Diagrams](./diagrams)

### ServiceList
- [MicroWaveDeviceGatekeeper+services](./MicroWaveDeviceGatekeeper+services.yaml)

### ProfileList and ProfileInstanceList
- [MicroWaveDeviceGatekeeper+profiles](./MicroWaveDeviceGatekeeper+profiles.yaml)
- [MicroWaveDeviceGatekeeper+profileInstances](./MicroWaveDeviceGatekeeper+profileInstances.yaml)

### ForwardingList
- [MicroWaveDeviceGatekeeper+forwardings](./MicroWaveDeviceGatekeeper+forwardings.yaml)

### Open API specification (Swagger)
- [MicroWaveDeviceGatekeeper](./MicroWaveDeviceGatekeeper.yaml)

### CONFIGfile (JSON)
- [MicroWaveDeviceGatekeeper+config](./MicroWaveDeviceGatekeeper+config.json)

### Latest Update  

**1.1.0**  
This release updates the MWDG for functionality required by BackupAndRestore.  

- adds 7 RPCs for backup and restore
- adds PUT paths for configuring related configuration attributes
- adds throtteling (maximum numbers of parallel requests and requests per minute)

Details are found in [v1.1.0_spec](https://github.com/openBackhaul/MicroWaveDeviceGatekeeper/milestone/3).  


**1.0.2**  
The v1.0.2 release adds the following specification changes:  
- update the specification to use the new ApplicationPattern release 2.1.2  
- operation client update for NP to the latest NP spec version 1.0.2  

There were no additions or changes to individual services or other bug fixes.

### Comments
./.
