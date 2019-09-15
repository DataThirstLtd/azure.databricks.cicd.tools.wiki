---
external help file: azure.databricks.cicd.tools-help.xml
Module Name: azure.databricks.cicd.tools
online version:
schema: 2.0.0
---

# Update-DatabricksClusterResize

## SYNOPSIS
Resize number of workers in a Databricks cluster

## SYNTAX

```
Update-DatabricksClusterResize [[-BearerToken] <String>] [[-Region] <String>] [-ClusterId] <String>
 [-MinNumberOfWorkers] <Int32> [-MaxNumberOfWorkers] <Int32> [<CommonParameters>]
```

## DESCRIPTION
Resize number of workers in a Databricks cluster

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

### -ClusterId
{{ Fill ClusterId Description }}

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

### -MinNumberOfWorkers
Min number of workers for cluster that will run the job.
If the same as $MaxNumberOfWorkers autoscale is disabled.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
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
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Author: Simon D'Morias / Data Thirst Ltd

## RELATED LINKS
