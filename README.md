# Azure-VM-Script
Azure VM Script 

-----------------#Query for autoshutdown vms.txt-------------------
resources
| where type =~ "microsoft.compute/virtualmachines"
| extend vmId = tolower(id)
| project vmId, VMName = name, ResourceGroup = resourceGroup, subscriptionId
| join kind=leftouter (
    resources
    | where type =~ "microsoft.devtestlab/schedules"
    | where isnotempty(properties["targetResourceId"])
    | extend vmId = tolower(tostring(properties["targetResourceId"]))
    | extend ShutdownTime = tostring(properties["dailyRecurrence"]["time"])
    | extend TimeZone = tostring(properties["timeZoneId"])
    | project vmId, ShutdownTime, TimeZone
) on vmId
| extend AutoShutdown = iff(isnotempty(ShutdownTime), "Enabled", "Disabled")
| where AutoShutdown == "Enabled"
| join kind=leftouter (
    resourcecontainers
    | where type =~ "microsoft.resources/subscriptions"
    | project subscriptionId, SubscriptionName = name
) on subscriptionId
| project SubscriptionName, VMName, ResourceGroup, AutoShutdown, ShutdownTime, TimeZone
| order by SubscriptionName, ResourceGroup, VMName


--------------------------------------------------------------------
