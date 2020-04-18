Obtained from https://developer.cisco.com/meraki/api/#/rest/api-endpoints/action-batches/create-organization-action-batch

### Action Batches
* POST /organizations/{organizationId}/actionBatches
* DELETE /organizations/{organizationId}/actionBatches/{actionBatchId}
* GET /organizations/{organizationId}/actionBatches/{actionBatchId}
* GET /organizations/{organizationId}/actionBatches
* PUT /organizations/{organizationId}/actionBatches/{actionBatchId}
### Admins
* POST /organizations/{organizationId}/admins
* DELETE /organizations/{organizationId}/admins/{id}
* ~~GET /organizations/{organizationId}/admins~~
* PUT /organizations/{organizationId}/admins/{id}
### Alert Settings
* ~~GET /networks/{networkId}/alertSettings~~
* PUT /networks/{networkId}/alertSettings
### API Usage
* GET /organizations/{organizationId}/apiRequests
### Bluetooth Clients
* GET /networks/{networkId}/bluetoothClients/{bluetoothClientId}
* GET /networks/{networkId}/bluetoothClients
### Cameras
* POST /networks/{networkId}/cameras/{serial}/snapshot
* GET /networks/{networkId}/cameras/{serial}/videoLink
### Clients
* GET /devices/{serial}/clients
* GET /networks/{networkId}/clients/{clientId}
* GET /networks/{networkId}/clients/{clientId}/events
* GET /networks/{networkId}/clients/{clientId}/latencyHistory
* GET /networks/{networkId}/clients/{clientId}/policy
* GET /networks/{networkId}/clients/{clientId}/splashAuthorizationStatus
* GET /networks/{networkId}/clients/{clientId}/trafficHistory
* GET /networks/{networkId}/clients/{clientId}/usageHistory
* GET /networks/{networkId}/clients
* POST /networks/{networkId}/clients/provision
* PUT /networks/{networkId}/clients/{clientId}/policy
* PUT /networks/{networkId}/clients/{clientId}/splashAuthorizationStatus
### Config Templates
* DELETE /organizations/{organizationId}/configTemplates/{configTemplateId}
* GET /organizations/{organizationId}/configTemplates
### Connectivity Monitoring Destinations
* GET /networks/{networkId}/connectivityMonitoringDestinations
* PUT /networks/{networkId}/connectivityMonitoringDestinations
### Content Filtering Categories
* GET /networks/{networkId}/contentFiltering/categories
### Content Filtering Rules
* GET /networks/{networkId}/contentFiltering
* PUT /networks/{networkId}/contentFiltering
### Dashboard Branding Policies
* POST /organizations/{organizationId}/brandingPolicies
* DELETE /organizations/{organizationId}/brandingPolicies/{brandingPolicyId}
* GET /organizations/{organizationId}/brandingPolicies
* GET /organizations/{organizationId}/brandingPolicies/priorities
* GET /organizations/{organizationId}/brandingPolicies/{brandingPolicyId}
* PUT /organizations/{organizationId}/brandingPolicies/priorities
* PUT /organizations/{organizationId}/brandingPolicies/{brandingPolicyId}
### Devices
* POST /networks/{networkId}/devices/{serial}/blinkLeds
* POST /networks/{networkId}/devices/claim
* GET /networks/{networkId}/devices/{serial}
* GET /networks/{networkId}/devices/{serial}/lldp_cdp
* GET /networks/{networkId}/devices/{serial}/lossAndLatencyHistory
* GET /networks/{networkId}/devices/{serial}/performance
* GET /networks/{networkId}/devices/{serial}/uplink
* ~~GET /networks/{networkId}/devices~~
* ~~GET /organizations/{organizationId}/devices~~
* POST /networks/{networkId}/devices/{serial}/reboot
* POST /networks/{networkId}/devices/{serial}/remove
* PUT /networks/{networkId}/devices/{serial}
### Events
* GET /networks/{networkId}/events
* GET /networks/{networkId}/events/eventTypes
### Firewalled Services
* GET /networks/{networkId}/firewalledServices/{service}
* GET /networks/{networkId}/firewalledServices
* PUT /networks/{networkId}/firewalledServices/{service}
### Floorplans
* POST /networks/{networkId}/floorPlans
* DELETE /networks/{networkId}/floorPlans/{floorPlanId}
* GET /networks/{networkId}/floorPlans/{floorPlanId}
* GET /networks/{networkId}/floorPlans
* PUT /networks/{networkId}/floorPlans/{floorPlanId}
### Group Policies
* POST /networks/{networkId}/groupPolicies
* DELETE /networks/{networkId}/groupPolicies/{groupPolicyId}
* GET /networks/{networkId}/groupPolicies
* GET /networks/{networkId}/groupPolicies/{groupPolicyId}
* PUT /networks/{networkId}/groupPolicies/{groupPolicyId}
### HTTP Servers
* POST /networks/{networkId}/httpServers
* POST /networks/{networkId}/httpServers/webhookTests
* DELETE /networks/{networkId}/httpServers/{id}
* GET /networks/{networkId}/httpServers/{id}
* GET /networks/{networkId}/httpServers
* GET /networks/{networkId}/httpServers/webhookTests/{id}
* PUT /networks/{networkId}/httpServers/{id}
### Intrusion Settings
* GET /networks/{networkId}/security/intrusionSettings
* GET /organizations/{organizationId}/security/intrusionSettings
* PUT /networks/{networkId}/security/intrusionSettings
* PUT /organizations/{organizationId}/security/intrusionSettings
### Licenses
* POST /organizations/{organizationId}/licenses/assignSeats
* GET /organizations/{organizationId}/licenses/{licenseId}
* GET /organizations/{organizationId}/licenses
* POST /organizations/{organizationId}/licenses/move
* POST /organizations/{organizationId}/licenses/moveSeats
* POST /organizations/{organizationId}/licenses/renewSeats
* PUT /organizations/{organizationId}/licenses/{licenseId}
### Malware Settings
...