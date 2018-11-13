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
New-DatabricksCluster [-BearerToken] <String> [-Region] <String> [-ClusterName] <String>
 [-SparkVersion] <String> [-NodeType] <String> [[-DriverNodeType] <String>] [-MinNumberOfWorkers] <Int32>
 [-MaxNumberOfWorkers] <Int32> [[-AutoTerminationMinutes] <Int32>] [[-Spark_conf] <String>]
 [[-CustomTags] <String[]>] [[-InitScripts] <String[]>] [[-SparkEnvVars] <String[]>] [-UniqueNames] [-Update]
 [[-PythonVersion] <String>] [<CommonParameters>]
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

Required: True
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

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ClusterName
{{Fill ClusterName Description}}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SparkVersion
Spark version for cluster.
Example: 4.0.x-scala2.11
See Get-DatabricksSparkVersions

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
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

Required: True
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

Required: True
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

Required: True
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
{{Fill Spark_conf Description}}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CustomTags
Custom Tags to set, provide key value pair array as Json string.
Example: '{"key": "CreatedBy", "value": "simon"}', '{"key":"Date","value":"1st Jan 2000"}'

```yaml
Type: String[]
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
Example: '{"key": "Script1", "value": "dbfs:/script/script1"}', '{"key":"Script2","value":"dbfs:/script/script2"}'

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
An object containing a set of optional, user-specified environment variable key-value pairs.
Key-value pairs of the form (X,Y) are exported as is (i.e., export X='Y') while launching the driver and workers.
Example: '{"key": "SPARK_WORKER_MEMORY", "value": "28000m"}', '{"key":"SPARK_LOCAL_DIRS","value":"/local_disk0"}'

```yaml
Type: String[]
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
2 or 3 - defaults to 2.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 14
Default value: 2
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable.
For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Author: Simon D'Morias / Data Thirst Ltd

## RELATED LINKS
