---
external help file: azure.databricks.cicd.tools-help.xml
Module Name: azure.databricks.cicd.tools
online version:
schema: 2.0.0
---

# Get-DatabricksGroupMembers

## SYNOPSIS
Get a list of members of a group.

## SYNTAX

```
Get-DatabricksGroupMembers [[-BearerToken] <String>] [[-Region] <String>] [-GroupName] <String>
 [<CommonParameters>]
```

## DESCRIPTION
Get a list of members of a group.
If GroupName is not set, all Databricks users will be returned.

## EXAMPLES

### EXAMPLE 1
```
Get-DatabricksGroupMembers -BearerToken $BearerToken -Region $Region -GroupName acme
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

### -GroupName
Name of the group for which you want to list members.
If not provided, all Databricks users will be returned.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Author: Tadeusz Balcer.

## RELATED LINKS
