---
external help file: azure.databricks.cicd.tools-help.xml
Module Name: azure.databricks.cicd.tools
online version:
schema: 2.0.0
---

# Get-DatabricksPermissionLevels

## SYNOPSIS
Gets a list of permission levels available for an object

## SYNTAX

```
Get-DatabricksPermissionLevels [[-BearerToken] <String>] [[-Region] <String>] [-DatabricksObjectType] <String>
 [-DatabricksObjectId] <String> [<CommonParameters>]
```

## DESCRIPTION
Gets a list of permission levels available for an object

## EXAMPLES

### EXAMPLE 1
```
Get-DatabricksPermissionLevels -BearerToken $BearerToken -Region $Region -DatabricksObjectType "job" -DatabricksObjectId 121
```

This example creates a scope called Test1 if it does not exist and a secret called MySecretName with a value of P@ssword.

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

### -DatabricksObjectType
Job, Cluster or Instance-pool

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

### -DatabricksObjectId
JobUd, ClusterId or Instance-poolId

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Author: Simon D'Morias / Data Thirst Ltd

## RELATED LINKS
