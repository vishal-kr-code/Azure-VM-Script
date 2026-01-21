# Azure-VM-Script
Azure VM Script 

-----------------#Autoshutdown_enabled.ps1-------------------
Connect-AzAccount

$subscriptions = Get-AzSubscription
$results = [System.Collections.Generic.List[object]]::new()

foreach ($sub in $subscriptions) {

    Write-Host "Processing subscription: $($sub.Name)"
    Set-AzContext -SubscriptionId $sub.Id | Out-Null

    $vms = Get-AzVM

    $schedules = Get-AzResource `
        -ResourceType "Microsoft.DevTestLab/schedules" `
        -ExpandProperties

    foreach ($vm in $vms) {

        $vmId = $vm.Id.ToLower()

        $schedule = $schedules | Where-Object {
            $_.Properties.targetResourceId -and
            $_.Properties.targetResourceId.ToLower() -eq $vmId
        }

        if ($schedule) {
            $results.Add([PSCustomObject]@{
                Subscription  = $sub.Name
                VMName        = $vm.Name
                ResourceGroup = $vm.ResourceGroupName
                ShutdownTime  = $schedule.Properties.dailyRecurrence.time
                TimeZone      = $schedule.Properties.timeZoneId
                AutoShutdown  = "Enabled"
            })
        }
    }
}

if (-not (Test-Path $exportPath)) {
    New-Item -ItemType Directory -Path $exportPath | Out-Null
}

$csvPath = "$exportPath\AutoShutdownVMs.csv"
$results | Export-Csv -Path $csvPath -NoTypeInformation -Encoding UTF8

Write-Host "Auto-shutdown VM report exported to $csvPath"

--------------------------------------------------------------------
