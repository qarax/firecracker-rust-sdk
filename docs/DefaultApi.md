# \DefaultApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_snapshot**](DefaultApi.md#create_snapshot) | **PUT** /snapshot/create | Creates a full or diff snapshot. Post-boot only.
[**create_sync_action**](DefaultApi.md#create_sync_action) | **PUT** /actions | Creates a synchronous action.
[**delete_guest_device_passthrough_by_id**](DefaultApi.md#delete_guest_device_passthrough_by_id) | **DELETE** /device-passthrough/{id} | Hot-unplugs a passthrough device. Post-boot only.
[**delete_guest_drive_by_id**](DefaultApi.md#delete_guest_drive_by_id) | **DELETE** /drives/{drive_id} | Hot-unplugs a drive. Post-boot only.
[**delete_guest_network_interface_by_id**](DefaultApi.md#delete_guest_network_interface_by_id) | **DELETE** /network-interfaces/{iface_id} | Hot-unplugs a network interface. Post-boot only.
[**delete_guest_pmem_by_id**](DefaultApi.md#delete_guest_pmem_by_id) | **DELETE** /pmem/{id} | Hot-unplugs a pmem device. Post-boot only.
[**describe_balloon_config**](DefaultApi.md#describe_balloon_config) | **GET** /balloon | Returns the current balloon device configuration.
[**describe_balloon_hinting**](DefaultApi.md#describe_balloon_hinting) | **GET** /balloon/hinting/status | Returns the balloon hinting statistics, only if enabled pre-boot.
[**describe_balloon_stats**](DefaultApi.md#describe_balloon_stats) | **GET** /balloon/statistics | Returns the latest balloon device statistics, only if enabled pre-boot.
[**describe_instance**](DefaultApi.md#describe_instance) | **GET** / | Returns general information about an instance.
[**get_enclave_configuration**](DefaultApi.md#get_enclave_configuration) | **GET** /enclave | Gets the Nitro Enclave VM configuration.
[**get_export_vm_config**](DefaultApi.md#get_export_vm_config) | **GET** /vm/config | Gets the full VM configuration.
[**get_firecracker_version**](DefaultApi.md#get_firecracker_version) | **GET** /version | Gets the Firecracker version.
[**get_machine_configuration**](DefaultApi.md#get_machine_configuration) | **GET** /machine-config | Gets the machine configuration of the VM.
[**get_memory_hotplug**](DefaultApi.md#get_memory_hotplug) | **GET** /hotplug/memory | Retrieves the status of the hotpluggable memory
[**get_mmds**](DefaultApi.md#get_mmds) | **GET** /mmds | Get the MMDS data store.
[**load_snapshot**](DefaultApi.md#load_snapshot) | **PUT** /snapshot/load | Loads a snapshot. Pre-boot only.
[**patch_balloon**](DefaultApi.md#patch_balloon) | **PATCH** /balloon | Updates a balloon device.
[**patch_balloon_stats_interval**](DefaultApi.md#patch_balloon_stats_interval) | **PATCH** /balloon/statistics | Updates a balloon device statistics polling interval.
[**patch_guest_drive_by_id**](DefaultApi.md#patch_guest_drive_by_id) | **PATCH** /drives/{drive_id} | Updates the properties of a drive. Post-boot only.
[**patch_guest_network_interface_by_id**](DefaultApi.md#patch_guest_network_interface_by_id) | **PATCH** /network-interfaces/{iface_id} | Updates the rate limiters applied to a network interface. Post-boot only.
[**patch_guest_pmem_by_id**](DefaultApi.md#patch_guest_pmem_by_id) | **PATCH** /pmem/{id} | Updates the rate limiter of a pmem device. Post-boot only.
[**patch_machine_configuration**](DefaultApi.md#patch_machine_configuration) | **PATCH** /machine-config | Partially updates the Machine Configuration of the VM. Pre-boot only.
[**patch_memory_hotplug**](DefaultApi.md#patch_memory_hotplug) | **PATCH** /hotplug/memory | Updates the size of the hotpluggable memory region
[**patch_mmds**](DefaultApi.md#patch_mmds) | **PATCH** /mmds | Updates the MMDS data store.
[**patch_vm**](DefaultApi.md#patch_vm) | **PATCH** /vm | Updates the microVM state.
[**put_balloon**](DefaultApi.md#put_balloon) | **PUT** /balloon | Creates or updates a balloon device.
[**put_cpu_configuration**](DefaultApi.md#put_cpu_configuration) | **PUT** /cpu-config | Configures CPU features flags for the vCPUs of the guest VM. Pre-boot only.
[**put_enclave_configuration**](DefaultApi.md#put_enclave_configuration) | **PUT** /enclave | Configures the Nitro Enclave options. Pre-boot only.
[**put_entropy_device**](DefaultApi.md#put_entropy_device) | **PUT** /entropy | Creates an entropy device. Pre-boot only.
[**put_guest_boot_source**](DefaultApi.md#put_guest_boot_source) | **PUT** /boot-source | Creates or updates the boot source. Pre-boot only.
[**put_guest_device_passthrough_by_id**](DefaultApi.md#put_guest_device_passthrough_by_id) | **PUT** /device-passthrough/{id} | Creates or updates a passthrough device.
[**put_guest_drive_by_id**](DefaultApi.md#put_guest_drive_by_id) | **PUT** /drives/{drive_id} | Creates or updates a drive. Pre-boot only.
[**put_guest_network_interface_by_id**](DefaultApi.md#put_guest_network_interface_by_id) | **PUT** /network-interfaces/{iface_id} | Creates a network interface. Pre-boot only.
[**put_guest_pmem_by_id**](DefaultApi.md#put_guest_pmem_by_id) | **PUT** /pmem/{id} | Creates or updates a pmem device. Pre-boot only.
[**put_guest_vsock**](DefaultApi.md#put_guest_vsock) | **PUT** /vsock | Creates/updates a vsock device. Pre-boot only.
[**put_logger**](DefaultApi.md#put_logger) | **PUT** /logger | Initializes the logger by specifying a named pipe or a file for the logs output.
[**put_machine_configuration**](DefaultApi.md#put_machine_configuration) | **PUT** /machine-config | Updates the Machine Configuration of the VM. Pre-boot only.
[**put_memory_hotplug**](DefaultApi.md#put_memory_hotplug) | **PUT** /hotplug/memory | Configures the hotpluggable memory
[**put_metrics**](DefaultApi.md#put_metrics) | **PUT** /metrics | Initializes the metrics system by specifying a named pipe or a file for the metrics output.
[**put_mmds**](DefaultApi.md#put_mmds) | **PUT** /mmds | Creates a MMDS (Microvm Metadata Service) data store.
[**put_mmds_config**](DefaultApi.md#put_mmds_config) | **PUT** /mmds/config | Set MMDS configuration. Pre-boot only.
[**put_serial_device**](DefaultApi.md#put_serial_device) | **PUT** /serial | Configures the serial console
[**start_balloon_hinting**](DefaultApi.md#start_balloon_hinting) | **PATCH** /balloon/hinting/start | Starts a free page hinting run only if enabled pre-boot.
[**stop_balloon_hinting**](DefaultApi.md#stop_balloon_hinting) | **PATCH** /balloon/hinting/stop | Stops a free page hinting run only if enabled pre-boot.



## create_snapshot

> create_snapshot(body)
Creates a full or diff snapshot. Post-boot only.

Creates a snapshot of the microVM state. The microVM should be in the `Paused` state.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**SnapshotCreateParams**](SnapshotCreateParams.md) | The configuration used for creating a snapshot. | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_sync_action

> create_sync_action(info)
Creates a synchronous action.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**info** | [**InstanceActionInfo**](InstanceActionInfo.md) |  | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_guest_device_passthrough_by_id

> delete_guest_device_passthrough_by_id(id, body)
Hot-unplugs a passthrough device. Post-boot only.

Removes the passthrough device with the ID specified by the id path parameter. The device must have been placed behind a PCIe root port. When the optional force flag is not set, the detach is graceful; the guest is notified and Firecracker waits for a guest acknowledgement before actually removing the device. When force is set, then the device is removed immediately. In either case the DELETE request is non-blocking.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id of the passthrough device | [required] |
**body** | Option<[**UnplugParams**](UnplugParams.md)> | Hot-unplug properties |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_guest_drive_by_id

> delete_guest_drive_by_id(drive_id, body)
Hot-unplugs a drive. Post-boot only.

Removes the drive with the ID specified by the drive_id path parameter. The device must have been placed behind a PCIe root port. When the optional force flag is not set, the detach is graceful; the guest is notified and Firecracker waits for a guest acknowledgement before actually removing the device. When force is set, then the device is removed immediately. In either case the DELETE request is non-blocking.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**drive_id** | **String** | The id of the guest drive | [required] |
**body** | Option<[**UnplugParams**](UnplugParams.md)> | Hot-unplug properties |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_guest_network_interface_by_id

> delete_guest_network_interface_by_id(iface_id, body)
Hot-unplugs a network interface. Post-boot only.

Removes the network interface with the ID specified by the iface_id path parameter. The device must have been placed behind a PCIe root port. When the optional force flag is not set, the detach is graceful; the guest is notified and Firecracker waits for a guest acknowledgement before actually removing the device. When force is set, then the device is removed immediately. In either case the DELETE request is non-blocking.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**iface_id** | **String** | The id of the guest network interface | [required] |
**body** | Option<[**UnplugParams**](UnplugParams.md)> | Hot-unplug properties |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_guest_pmem_by_id

> delete_guest_pmem_by_id(id, body)
Hot-unplugs a pmem device. Post-boot only.

Removes the pmem device with the ID specified by the id path parameter. The device must have been placed behind a PCIe root port. When the optional force flag is not set, the detach is graceful; the guest is notified and Firecracker waits for a guest acknowledgement before actually removing the device. When force is set, then the device is removed immediately. In either case the DELETE request is non-blocking.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id of the guest pmem device | [required] |
**body** | Option<[**UnplugParams**](UnplugParams.md)> | Hot-unplug properties |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## describe_balloon_config

> models::Balloon describe_balloon_config()
Returns the current balloon device configuration.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::Balloon**](Balloon.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## describe_balloon_hinting

> models::BalloonHintingStatus describe_balloon_hinting()
Returns the balloon hinting statistics, only if enabled pre-boot.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::BalloonHintingStatus**](BalloonHintingStatus.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## describe_balloon_stats

> models::BalloonStats describe_balloon_stats()
Returns the latest balloon device statistics, only if enabled pre-boot.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::BalloonStats**](BalloonStats.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## describe_instance

> models::InstanceInfo describe_instance()
Returns general information about an instance.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::InstanceInfo**](InstanceInfo.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_enclave_configuration

> models::EnclaveConfig get_enclave_configuration()
Gets the Nitro Enclave VM configuration.

Returns the VM's enclave-specific configuration options.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::EnclaveConfig**](EnclaveConfig.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_export_vm_config

> models::FullVmConfiguration get_export_vm_config()
Gets the full VM configuration.

Gets configuration for all VM resources. If the VM is restored from a snapshot, the boot-source, machine-config.smt and machine-config.cpu_template will be empty.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::FullVmConfiguration**](FullVmConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_firecracker_version

> models::FirecrackerVersion get_firecracker_version()
Gets the Firecracker version.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::FirecrackerVersion**](FirecrackerVersion.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_machine_configuration

> models::MachineConfiguration get_machine_configuration()
Gets the machine configuration of the VM.

Gets the machine configuration of the VM. When called before the PUT operation, it will return the default values for the vCPU count (=1), memory size (=128 MiB). By default SMT is disabled and there is no CPU Template.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::MachineConfiguration**](MachineConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_memory_hotplug

> models::MemoryHotplugStatus get_memory_hotplug()
Retrieves the status of the hotpluggable memory

Reuturn the status of the hotpluggable memory. This can be used to follow the progress of the guest after a PATCH API.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::MemoryHotplugStatus**](MemoryHotplugStatus.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_mmds

> std::collections::HashMap<String, serde_json::Value> get_mmds()
Get the MMDS data store.

Disabled if `disable_host_get` is set in the MMDS configuration.

### Parameters

This endpoint does not need any parameter.

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## load_snapshot

> load_snapshot(body)
Loads a snapshot. Pre-boot only.

Loads the microVM state from a snapshot. Only accepted on a fresh Firecracker process (before configuring any resource other than the Logger and Metrics).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**SnapshotLoadParams**](SnapshotLoadParams.md) | The configuration used for loading a snapshot. | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_balloon

> patch_balloon(body)
Updates a balloon device.

Updates an existing balloon device, before or after machine startup. Will fail if update is not possible.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**BalloonUpdate**](BalloonUpdate.md) | Balloon properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_balloon_stats_interval

> patch_balloon_stats_interval(body)
Updates a balloon device statistics polling interval.

Updates an existing balloon device statistics interval, before or after machine startup. Will fail if update is not possible.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**BalloonStatsUpdate**](BalloonStatsUpdate.md) | Balloon properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_guest_drive_by_id

> patch_guest_drive_by_id(drive_id, body)
Updates the properties of a drive. Post-boot only.

Updates the properties of the drive with the ID specified by drive_id path parameter. Will fail if update is not possible.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**drive_id** | **String** | The id of the guest drive | [required] |
**body** | [**PartialDrive**](PartialDrive.md) | Guest drive properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_guest_network_interface_by_id

> patch_guest_network_interface_by_id(iface_id, body)
Updates the rate limiters applied to a network interface. Post-boot only.

Updates the rate limiters applied to a network interface.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**iface_id** | **String** | The id of the guest network interface | [required] |
**body** | [**PartialNetworkInterface**](PartialNetworkInterface.md) | A subset of the guest network interface properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_guest_pmem_by_id

> patch_guest_pmem_by_id(id, body)
Updates the rate limiter of a pmem device. Post-boot only.

Updates the rate limiter applied to the pmem device with the ID specified by the id path parameter.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id of the guest pmem device | [required] |
**body** | [**PartialPmem**](PartialPmem.md) | Pmem rate limiter properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_machine_configuration

> patch_machine_configuration(body)
Partially updates the Machine Configuration of the VM. Pre-boot only.

Partially updates the Virtual Machine Configuration with the specified input. If any of the parameters has an incorrect value, the whole update fails.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | Option<[**MachineConfiguration**](MachineConfiguration.md)> | A subset of Machine Configuration Parameters |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_memory_hotplug

> patch_memory_hotplug(body)
Updates the size of the hotpluggable memory region

Updates the size of the hotpluggable memory region. The guest will plug and unplug memory to hit the requested memory.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**MemoryHotplugSizeUpdate**](MemoryHotplugSizeUpdate.md) | Hotpluggable memory size update | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_mmds

> patch_mmds(body)
Updates the MMDS data store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | Option<[**std::collections::HashMap<String, serde_json::Value>**](SerdeJson__Value.md)> | The MMDS data store patch JSON. |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_vm

> patch_vm(body)
Updates the microVM state.

Sets the desired state (Paused or Resumed) for the microVM. While Paused, the vCPUs are paused and the VMM thread only serves API requests, so no device emulation runs.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**Vm**](Vm.md) | The microVM state | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_balloon

> put_balloon(body)
Creates or updates a balloon device.

Creates a new balloon device if one does not already exist, otherwise updates it, before machine startup. This will fail after machine startup. Will fail if update is not possible.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**Balloon**](Balloon.md) | Balloon properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_cpu_configuration

> put_cpu_configuration(body)
Configures CPU features flags for the vCPUs of the guest VM. Pre-boot only.

Provides configuration to the Firecracker process to specify vCPU resource configuration prior to launching the guest machine.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | Option<[**CpuConfig**](CpuConfig.md)> | CPU configuration request |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_enclave_configuration

> put_enclave_configuration(body)
Configures the Nitro Enclave options. Pre-boot only.

Configures Firecracker to launch a Nitro Enclave backed guest. Omitted properties use their documented defaults. This operation fails after the guest has started or when the configuration is invalid.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**EnclaveConfig**](EnclaveConfig.md) | Nitro Enclave configuration | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_entropy_device

> put_entropy_device(body)
Creates an entropy device. Pre-boot only.

Enables an entropy device that provides high-quality random data to the guest.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**EntropyDevice**](EntropyDevice.md) | Guest entropy device properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_guest_boot_source

> put_guest_boot_source(body)
Creates or updates the boot source. Pre-boot only.

Creates new boot source if one does not already exist, otherwise updates it. Will fail if update is not possible.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**BootSource**](BootSource.md) | Guest boot source properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_guest_device_passthrough_by_id

> put_guest_device_passthrough_by_id(id, body)
Creates or updates a passthrough device.

Before boot, creates new passthrough device with ID specified by id parameter. If a device with the specified ID already exists, it updates device state based on new input. After boot, hot-plugs a new passthrough device behind a free PCIe root port. Updates of existing devices are not supported after boot.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id of the passthrough device | [required] |
**body** | [**DevicePassthrough**](DevicePassthrough.md) | passthrough device properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_guest_drive_by_id

> put_guest_drive_by_id(drive_id, body)
Creates or updates a drive. Pre-boot only.

Creates new drive with ID specified by drive_id path parameter. If a drive with the specified ID already exists, updates its state based on new input. Will fail if update is not possible.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**drive_id** | **String** | The id of the guest drive | [required] |
**body** | [**Drive**](Drive.md) | Guest drive properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_guest_network_interface_by_id

> put_guest_network_interface_by_id(iface_id, body)
Creates a network interface. Pre-boot only.

Creates new network interface with ID specified by iface_id path parameter.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**iface_id** | **String** | The id of the guest network interface | [required] |
**body** | [**NetworkInterface**](NetworkInterface.md) | Guest network interface properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_guest_pmem_by_id

> put_guest_pmem_by_id(id, body)
Creates or updates a pmem device. Pre-boot only.

Creates new pmem device with ID specified by id parameter. If a pmem device with the specified ID already exists, updates its state based on new input. Will fail if update is not possible.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id of the guest pmem device | [required] |
**body** | [**Pmem**](Pmem.md) | Guest pmem device properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_guest_vsock

> put_guest_vsock(body)
Creates/updates a vsock device. Pre-boot only.

The first call creates the device with the configuration specified in body. Subsequent calls will update the device configuration. May fail if update is not possible.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**Vsock**](Vsock.md) | Guest vsock properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_logger

> put_logger(body)
Initializes the logger by specifying a named pipe or a file for the logs output.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**Logger**](Logger.md) | Logging system description | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_machine_configuration

> put_machine_configuration(body)
Updates the Machine Configuration of the VM. Pre-boot only.

Updates the Virtual Machine Configuration with the specified input. Firecracker starts with default values for vCPU count (=1) and memory size (=128 MiB). A KVM microVM supports at most 64 vCPUs. A Nitro Enclave VM's maximum depends on the underlying hardware, up to an arbitrary hard cap of 1024. The vCPU count is validated against the limit for the VM being started when the VM is started rather than at configuration time, so a count above it is rejected then. A vCPU count of zero, or an odd count with SMT enabled, is still rejected at configuration time. With SMT enabled, the vCPU count is required to be either 1 or an even number; otherwise there are no restrictions regarding the vCPU count. If 2M hugetlbfs pages are specified, then `mem_size_mib` must be a multiple of 2. If any of the parameters has an incorrect value, the whole update fails. All parameters that are optional and are not specified are set to their default values (smt = false, track_dirty_pages = false, cpu_template = None, huge_pages = None).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | Option<[**MachineConfiguration**](MachineConfiguration.md)> | Machine Configuration Parameters |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_memory_hotplug

> put_memory_hotplug(body)
Configures the hotpluggable memory

Configure the hotpluggable memory, which is a virtio-mem device, with an associated memory area that can be hot(un)plugged in the guest on demand using the PATCH API.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**MemoryHotplugConfig**](MemoryHotplugConfig.md) | Hotpluggable memory configuration | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_metrics

> put_metrics(body)
Initializes the metrics system by specifying a named pipe or a file for the metrics output.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**Metrics**](Metrics.md) | Metrics system description | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_mmds

> put_mmds(body)
Creates a MMDS (Microvm Metadata Service) data store.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | Option<[**std::collections::HashMap<String, serde_json::Value>**](SerdeJson__Value.md)> | The MMDS data store as JSON. |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_mmds_config

> put_mmds_config(body)
Set MMDS configuration. Pre-boot only.

Configures MMDS version, IPv4 address used by the MMDS network stack and interfaces that allow MMDS requests.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**MmdsConfig**](MmdsConfig.md) | The MMDS configuration as JSON. | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## put_serial_device

> put_serial_device(body)
Configures the serial console

Configure the serial console, which the guest can write its kernel logs to. Has no effect if the serial console is not also enabled on the guest kernel command line

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | [**SerialDevice**](SerialDevice.md) | Serial console properties | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## start_balloon_hinting

> start_balloon_hinting(body)
Starts a free page hinting run only if enabled pre-boot.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**body** | Option<[**BalloonStartCmd**](BalloonStartCmd.md)> | When the device completes the hinting whether we should automatically ack this. |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## stop_balloon_hinting

> stop_balloon_hinting()
Stops a free page hinting run only if enabled pre-boot.

### Parameters

This endpoint does not need any parameter.

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

