$MyClusterName = "<enter cluster name>";
$MyClusterLocation = "South Central US<enter valid location>";
$NumClusterNodes = 2;
$MyClusterVersion = "3.6";
$MyHDInsightUserName = "<cluster_admin>"
$MyHDInsightPwd = "<enter_password>"
$MyHDinsightSSHuser = "<sshuser>"
$MyHDInsightSshPwd = "<ssh_password>"
$MyDefaultContainerName = "<Storage_container_name>"
$clusterResourceGroupName = "<Resource_group_name>"
$subid = "<your_sub_id>"
$clusterOS = "Linux"
Login-AzureRmAccount
Select-AzureRmSubscription -SubscriptionId $subid

#storage Key
$primaryStorageAcctName = "<storage_acc>"
$primaryStorageResourceGroupName = "<RG NAME>"
$storageAccountKey = (Get-AzureRmStorageAccountKey -ResourceGroupName $primaryStorageResourceGroupName -Name $primaryStorageAcctName).Value[0]
$config = New-AzureRmHDInsightClusterConfig `
    -ClusterType "RServer" `
    -EdgeNodeSize "Standard_D12_v2"

$rserverConfig = @{"RStudio"="true"}
$config = $config | Add-AzureRmHDInsightConfigValues `
    -RServer $rserverConfig


Add-AzureRmHDInsightStorage -Config $config -StorageAccountName "$primaryStorageAcctName.blob.core.windows.net" -StorageAccountKey $storageAccountKey


#credentials
$HdInsightPwd = ConvertTo-SecureString $MyHDInsightPwd -AsPlainText -Force
$HdInsightCreds = New-Object System.Management.Automation.PSCredential ($MyHDInsightUserName, $HdInsightPwd)
$SSHpwd = ConvertTo-SecureString $MyHDInsightSshPwd -AsPlainText -Force
$SSHcred = New-Object System.Management.Automation.PSCredential ($MyHDinsightSSHuser, $HdInsightPwd)


New-AzureRmHDInsightCluster `
    -ClusterName $MyClusterName `
    -ResourceGroupName $clusterResourceGroupName `
    -HttpCredential $HdInsightCreds `
    -Location $MyClusterLocation `
    -DefaultStorageAccountName "$primaryStorageAcctName.blob.core.windows.net" `
    -DefaultStorageAccountKey $storageAccountKey `
    -DefaultStorageContainer $MyDefaultContainerName  `
    -ClusterSizeInNodes $NumClusterNodes `
    -OSType $clusterOS `
    -Version $MyClusterVersion `
    -SshCredential $SSHcred `
    -Config $config