## `system`

Describes various aspects of the system.

```yaml
system:
    name: example
    type: vmx-17
    os_vmw: other4xLinux64Guest
    firmware: efi
    secure_boot: true
```
### `name`

The name of the system.

### `type`

The system type. More specifically, the hardware version.

### `os_vmw`

The OS id.

### `secure_boot`

Boolean, whether to use secure boot.

### `default_configuration`

If multiple configurations are configured (see below), set the default configuration.

## `networks`

A dictionary with a network configuration for each item. The key must be unique and is an identifier that can be used below in the `hardware` configuration to connect to an `ethernet` device. Valid fields are `name` and `description`.

Example:
```yaml
networks:
    vm_network:
        name: "VM Network"
        description: "The VM Network network"
```

### `name`

The name of the network. Will be used in the OVF as a child of `NetworkSection` as the attribute `ovf:name` for the tag `Network:
```xml
<Network ovf:name="VM Network">
```

### `description`

Tex to describe this network, used for the chield `Description` of `Network`.

## `hardware`

A dictionary with unique keys, each identifying a hardware item. Each key can have any string value, but the keys `cpus` and `memory` are reserved.

Example:
```yaml
hardware:
    cpus: 2
    memory: 2048
    sata1:
        type: sata_controller
...
```


