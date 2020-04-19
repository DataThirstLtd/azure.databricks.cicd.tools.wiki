---
external help file: azure.databricks.cicd.tools-help.xml
Module Name: azure.databricks.cicd.tools
online version:
schema: 2.0.0
---

# New-DatabricksCluster

## SYNOPSIS
Creates a new Databricks cluster

## SYNTAX

```
New-DatabricksCluster [[-BearerToken] <String>] [[-Region] <String>] [[-ClusterName] <String>]
 [[-SparkVersion] <String>] [[-NodeType] <String>] [[-DriverNodeType] <String>] [[-MinNumberOfWorkers] <Int32>]
 [[-MaxNumberOfWorkers] <Int32>] [[-AutoTerminationMinutes] <Int32>] [[-Spark_conf] <Hashtable>]
 [[-CustomTags] <Hashtable>] [[-InitScripts] <String[]>] [[-SparkEnvVars] <Hashtable>] [-UniqueNames] [-Update]
 [[-PythonVersion] <String>] [[-ClusterLogPath] <String>] [[-InstancePoolId] <String>]
 [[-InputObject] <Object>] [<CommonParameters>]
```

## DESCRIPTION
Creates a new cluster

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -BearerToken
Your Databricks Bearer token to authenticate to your workspace (see User Settings in Databricks WebUI)

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Region
Azure Region - must match the URL of your Databricks workspace, example northeurope

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ClusterName
{{ Fill ClusterName Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SparkVersion
Spark version for cluster.
Example: 5.3.x-scala2.11
See Get-DatabricksSparkVersions

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -NodeType
Type of worker for cluster.
Example: Standard_D3_v2
See Get-DatabricksNodeTypes

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DriverNodeType
Type of Driver for cluster.
Example: Standard_D3_v2.
If not set it will default to $NodeType
See Get-DatabricksNodeTypes

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MinNumberOfWorkers
Min number of workers for cluster that will run the job.
If the same as $MaxNumberOfWorkers autoscale is disabled.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxNumberOfWorkers
Max number of workers for cluster that will run the job.
If the same as $MinNumberOfWorkers autoscale is disabled.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -AutoTerminationMinutes
Automatically terminates the cluster after it is inactive for this time in minutes.
If not set, this cluster will not be automatically terminated. 
If specified, the threshold must be between 10 and 10000 minutes.
You can also set this value to 0 to explicitly disable automatic termination.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Spark_conf
Hashtable. 
Example @{"spark.speculation"=$true; "spark.streaming.ui.retainedBatches"= 5}

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CustomTags
Custom Tags to set, provide hash table of tags.
Example: @{CreatedBy="SimonDM";NumOfNodes=2;CanDelete=$true}

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -InitScripts
Init scripts to run post creation.
As array of strings - paths must be full dbfs paths.
Example: "dbfs:/script/script1", "dbfs:/script/script2"

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 12
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SparkEnvVars
A hashtable containing a set of optional, user-specified environment variable key-value pairs.
Key-value pairs of the form (X,Y) are exported as is (i.e., export X='Y') while launching the driver and workers.
Example: @{SPARK_WORKER_MEMORY="29000m";SPARK_LOCAL_DIRS="/local_disk0"}

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: 13
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UniqueNames
Switch.
By default Databricks allows duplicate cluster names.
By setting this switch a check will be completed to see if this cluster exists.
If it does exist an error will be thrown making the script idempotent.
Defaults to False.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Update
Switch.
If the cluster name exist then update the configuration to this one.
Defaults to False.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -PythonVersion
2 or 3 - defaults to 3.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: 3
Accept pipeline input: False
Accept wildcard characters: False
```

### -ClusterLogPath
DBFS Location for Cluster logs - must start with dbfs:/
Example dbfs:/logs/mycluster

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 15
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -InstancePoolId
If you would liek to use nodes from an instance pool set the pool id 
https://docs.azuredatabricks.net/user-guide/instance-pools/index.html#instance-pools

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 16
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -InputObject
Pipe the contents of Get-DatabricksCluster or a json file

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 17
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Author: Simon D'Morias / Data Thirst Ltd

## RELATED LINKS
