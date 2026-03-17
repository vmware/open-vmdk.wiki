## `system` (required)

Describes various aspects of the system.

```yaml
system:
    name: example
    type: vmx-17
    os_vmw: other4xLinux64Guest
    firmware: efi
    secure_boot: true
```
### `default_configuration` (optional)

If multiple configurations are configured (see below), set the default configuration.

### `firmware`

Must be either `bios` or `efi`.

### `name` (required)

The name of the system.

### `no_default_configs`

Boolean to disable default hardware configurations.

### `os_cim`

The OS identifier in CIM format (default: 100)

### `os_name`

Name of the operating system. This is usually not needed, but can be set optionally.

### `os_vmw` (required)

The OS id.

### `secure_boot`

Boolean, whether to use secure boot.

### `type` (required)

The system type. More specifically, the hardware version. It's possible to set multiple versions, separated by spaces. The host will use the highest version it supports upon deployment.

## `networks` (required)

A dictionary with a network configuration for each item. The key must be unique and is an identifier that can be used below in the `hardware` configuration to connect to an `ethernet` device. Valid fields are `name` and `description`.

Example:
```yaml
networks:
    vm_network:
        name: "VM Network"
        description: "The VM Network network"
```

### `name`  (required)

The name of the network. Will be used in the OVF as a child of `NetworkSection` as the attribute `ovf:name` for the tag `Network:
```xml
<Network ovf:name="VM Network">
```

### `description`  (required)

Tex to describe this network, used for the chield `Description` of `Network`.

## `hardware`  (required)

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

### `cpus`  (required)

Set to the number of CPUs.

### `memory`  (required)

Set to the size of memory in megabyte units.

### Hardware Item Types

Valid values for `type` are below:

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

Optionally, an `address` key with the MAC address can be set.

#### `floppy`

A floppy device. Very similar to `cd_drive`, but does not need to be connected to a controller.

#### `hard_disk`

A hard disk. This can be set to an image file in streamable vmdk format with `disk_image` or a raw file image with `raw_image`, or an empty disk if `disk_capacity` is set. One of `disk_image`, `raw_image`, or `capacity` is required.

The vmdk file will be packed within the OVA. Alternatively, if `disk_capacity` is set, an empty disk will be created. Set size can be set with units, for example `100MB` or `12GB`.

##### `disk_id`

Optionally, set the id, as used for the attribute `rasd:HostResource` in the OVF file. Only needed if post processors use this. If not set, an id will be generated automatically.

##### `disk_capacity`

The disk capacity if the disk shall be empty. Mutually exclusive with `disk_image` and `raw_image`.

##### `disk_image` (required if neither `raw_image` nor `disk_capacity` are set)

Set the filename for the vmdk image. The file name should end with `.vmdk`. If `raw_image` is set, this is optional. If both `raw_image` and `disk_image` are set, the raw image, if it exists, will be converted, using `vmdk-convert`, to streamable VMDK format with the name set by `disk_image`.

##### `file_id`

Optionally, similar to `disk_id`, set the id, as used for the attribute `ovf:fileRef` in the OVF file. Only needed if post processors use this. If not set, an id will be generated automatically.

##### `parent` (required)

Mist be set to a controller of the types `nvme_controller` , `scsi_controller`, `sata_controller` or `ide_controller`.

##### `raw_image` (required if neither `disk_image` nor `disk_capacity` are set)

The file name should end with `.img`.

If set with `raw_image`, this raw image will be converted to streamable vmdk format if it exists and is either a file with the same name but the extension `.vmdk` (or as set with `disk_image`) exists and is older or does not exist. If the raw image does not exist, but a file with the extension `.vmdk` exists or a file set with `disk_image, that will be used.

##### `units`

Optionally, set the units to be used in the OVF file for `capacity`. This can be `byte`, `KB`, `MB`, `GB`, `TB`, or any of `byte * 2^10`, `byte * 2^20`, `byte * 2^30` or `byte * 2^40`. The default is `byte`. This is only useful if any post processors of the OVF file expect a specific unit.

#### `nvme_controller` , `scsi_controller`, `sata_controller` or `ide_controller`

A controller. Each controller can have 0 or more other devices attached.

#### `usb_controller`, `usb3_controller`

USB2 and US3 controller, respectively.

#### `video_card`

Video card.

Optional settings:

* `useAutoDetect`: Boolean (default: "false")
* `videoRamSizeInKB`: Memory size (default: "4096")
* `enable3DSupport`: Boolean (default: "false")
* `use3dRenderer`: Renderer type (default: "automatic")

#### `vmci`

VMCI device.

## `configurations` (optional)

Defines different deployment configurations that can be selected when deploying the OVA. Each configuration is identified by a unique key and contains settings that describe how the VM should be configured when that option is selected.

Example:

```yaml
configurations:
    tall:
        label: Tall
        description: Small configuration with minimal resources
    grande:
        label: Grande
        description: Medium configuration with balanced resources
        default: true
    venti:
        label: Venti
        description: Large configuration with maximum resources
```

These configurations can be referenced from hardware items using the `configuration` property to make certain hardware components available only in specific configurations.

### Configuration Properties

#### `label` (required)

The display name of the configuration that will be shown in the deployment UI.

#### `description` (required)

A text description explaining what this configuration provides.

#### `default` (optional)

Boolean value that, if set to `true`, makes this configuration the default selection. Only one configuration should have this set to `true`. 

Alternatively, the default configuration can be specified using the `default_configuration` property in the `system` section.

### Usage with Hardware Items

Hardware items can be made configuration-specific by setting their `configuration` property:

```yaml
hardware:
    cpus_small:
        type: cpus
        number: 2
        configuration: tall
    cpus_medium:
        type: cpus
        number: 4
        configuration: grande
    cpus_large:
        type: cpus
        number: 8
        configuration: venti
    memory_small:
        type: memory
        size: 2048
        configuration: tall
    memory_medium:
        type: memory
        size: 4096
        configuration: grande
    memory_large:
        type: memory
        size: 8192
        configuration: venti
```

This allows creating deployment options with different resource allocations or hardware configurations.

## `product_sections` (optional)

A list of product sections that provide information about the virtual appliance. Each product section can define product information and properties that can be configured during deployment.

Example:

```yaml
product_sections:
    - product: An Example VM
      class: foo
      vendor: A Company Inc.
      properties:
          vmname:
            type: string
            value: "Awesome Appliance"  

    - instance: bar
      transports:
        - iso
        - com.vmware.guestInfo
      categories:
          some: Some Properties
      properties:
          prop.int:
              user_configurable: true
              type: uint16
              value: '50000'
              description: "an unsigned integer"
              label: "integer"
              category: some
```

### Product Section Properties

#### `product` (optional)

The name of the product.

#### `vendor` (optional)

The vendor or company name.

#### `version` (optional)

The product version.

#### `full_version` (optional)

A more detailed version string.

#### `info` (optional)

Information about the installed software. Default is "Information about the installed software".

#### `class` (optional)

The class of the product section.

#### `instance` (optional)

The instance identifier for the product section.

#### `required` (optional)

Boolean indicating if the product section is required.

### Transport and Properties

#### `transports` (optional)

A list of transport methods for properties. Valid values are:
- `iso`: Properties are passed via an ISO image
- `com.vmware.guestInfo`: Properties are passed via VMware guestInfo

At least one transport method must be specified to make properties visible inside the guest.

#### `categories` (optional)

A dictionary of categories for grouping properties. Each entry has a key (category ID) and a value (category name).

Example:
```yaml
categories:
    network: Network Settings
    auth: Authentication Settings
```

#### `properties` (optional)

A dictionary of properties that can be configured during deployment. Each property is identified by a key and contains settings defining its behavior.

Each property can have the following settings:

##### `type` (required)

The data type of the property. Common types include:
- `string`: Text value
- `boolean`: True/false value
- `int`, `uint8`, `uint16`, `uint32`: Integer values
- `password`: Masked text input for sensitive data

##### `value` (optional)

The default value for the property. This can be either:

1. A simple string value:
   ```yaml
   value: default value
   ```

2. A dictionary with configuration-specific values:
   ```yaml
   value:
     default: default value  # Used when none of the specified configurations is selected
     configurations:
       tall: small value     # Value when 'tall' configuration is selected
       grande: medium value  # Value when 'grande' configuration is selected
       venti: large value    # Value when 'venti' configuration is selected
   ```

##### `configuration` (optional)

If set, the property will be only user configurable for that configuration (deployment option). `user_configurable` (see below) must be set as well.

##### `user_configurable` (optional)

Boolean indicating if the user can modify this property during deployment. Default is `false`.

If a `configuration` is set, the property will only be user configurable for that configuration (deployment option).

##### `qualifiers` (optional)

Additional qualifiers for the property.

##### `password` (optional)

Boolean indicating if this property contains sensitive information that should be masked. Default is `false`.

##### `label` (optional)

Display name for the property in the deployment UI.

##### `description` (optional)

Detailed description of the property.

##### `category` (optional)

References a category ID defined in the `categories` section to group related properties.

##### `required` (optional)

Boolean indicating if this property must be set. Default is `false`.

### Simplified Product Configuration

For simple cases, you can use the `product` section at the top level instead of `product_sections`:

```yaml
product:
    product: An Example VM
    vendor: A Company Inc.
    version: 1.0
```

This will create a single product section with the specified information.

## `annotation`

* `text`: The annotation text to include
* `file`: Path to a file containing the annotation text
* `info`: Information about the annotation (default: "Description of the Product")

The `text` and `file` options are mutually exclusive.

## `extra_configs`

A dictionary of VMware specific (`ExtraConfigs`) options. The name of the config is the key. The value is a dictionary with the required key `value`, and an optional boolean `required`. The type of the `value` can be `boolean`, `int` or `str`.
```
extra_configs:
    foo:
        required: false
        value: 123
```

## `eula`

* `text`: The license text to include
* `file`: Path to a file containing the license text
* `info`: Information about the license (default: "End User License Agreement")

The `text` and `file` options are mutually exclusive.

