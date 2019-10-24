---
external help file: azure.databricks.cicd.tools-help.xml
Module Name: azure.databricks.cicd.tools
online version:
schema: 2.0.0
---

# Remove-DatabricksInstancePool

## SYNOPSIS
Delete an instance pool from Databricks with given Id

## SYNTAX

```
Remove-DatabricksInstancePool [[-BearerToken] <String>] [[-Region] <String>] [-InstancePoolId] <String>
 [<CommonParameters>]
```

## DESCRIPTION
Delete an instance pool from Databricks with given Id

## EXAMPLES

### EXAMPLE 1
```
Remove-DatabricksInstancePool -BearerToken $BearerToken -Region $Region -JobId 10
```

## PARAMETERS

### -BearerToken
Your Databricks Bearer token to authenticate to your workspace (see User Settings in Datatbricks WebUI)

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

### -InstancePoolId
Id of the pool to delete

```yaml
Type: String
Parameter Sets: (All)
Aliases: instance_pool_id

Required: True
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Author: Simon D'Morias / Data Thirst Ltd

## RELATED LINKS
