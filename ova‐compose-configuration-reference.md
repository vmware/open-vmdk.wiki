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

A dictionary with unique keys, each identifying a hardware item. Each key can have any string value, but the keys `cpus` and `memory` are reserved. Each item in the dictionay, except `cpus` and `memory`, must have a `type` field, which can have any of the values below under "Hardware Items".

Example:
```yaml
hardware:
    cpus: 2
    memory: 2048
    sata1:
        type: sata_controller
...
```

Optionally, each `hardware` item can have a `configuration` setting. If set, the hardware item will be present only for that particular `configuration`. This is useful to have different memory sizes, number of CPUs per configuration, or make hardware items only present for a particular configuration.

### `cpus`

Set to the number of CPUs.

### `memory`

Set to the size of memory in megabyte units.

### Hardware items

#### `cd_drive`

A CD drive, optionally with an ISO image set with `image`. The file will be packed within the OVA. The controller to attach to must be set with `parent` to the id of the controller. Set `connected = true` to have the image connected on startup (default is `false`)

#### `cpus`

`cpus` can be set as a hardware type. In this case, the field `number` sets the number of CPUs. This is useful for different configurations.

#### `ethernet`

An ethernet device. The network must be set with `network` to one of the networks defined in the main `networks` section. Set `connected = false` to have the device disconnected on startup (default is `true`)

Example:
```yaml
    ethernet1:
        type: ethernet
        subtype: VmxNet3
        network: vm_network
```

#### `floppy`

A floppy device. Very similar to `cd_drive`, but does not need to be connected to a controller.

#### `hard_disk`

A hard disk. This can be set to an image file in streamable vmdk format with `disk_image` or a raw file image with `raw_image`, or an empty disk if `capacity` is set.

For `disk_image`, the file name should end with `.vmdk`. For `raw_image` it should end with `.img`.

If set with `raw_image`, this raw image will be converted to streamable vmdk format if it exists and is either newer if a file with the same name but the extension `.vmdk` exists and is older or does not exist. If the raw image does not exist, but a file with the extension `.vmdk` exists, that will be used, as if set with `disk_image`.

The file will be packed within the OVA. Alternatively, if `disk_capacity` is set, an empty disk will be created. Set size can be set with units, for example `100MB` or `12GB`.

#### `scsi_controller`, `sata_controller` or `ide_controller`

A controller. Each controller can have 0 or more other devices attached.

#### `usb_controller`

USB controller.

#### `video_card`

Video card.

#### `vmci`

VMCI device.

