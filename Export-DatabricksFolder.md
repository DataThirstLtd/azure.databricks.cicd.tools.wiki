---
external help file: azure.databricks.cicd.tools-help.xml
Module Name: azure.databricks.cicd.tools
online version:
schema: 2.0.0
---

# Export-DatabricksFolder

## SYNOPSIS
Pulls the contents of a Databricks folder (and subfolders) locally so that they can be committed to a repo

## SYNTAX

```
Export-DatabricksFolder [[-BearerToken] <String>] [[-Region] <String>] [-ExportPath] <String>
 [[-LocalOutputPath] <String>] [[-Format] <String>] [<CommonParameters>]
```

## DESCRIPTION
Pulls the contents of a Databricks folder (and subfolders) locally so that they can be committed to a repo

## EXAMPLES

### EXAMPLE 1
```
Export-DatabricksFolder -ExportPath $ExportPath -BearerToken $BearerToken -Region $Region -LocalOutputPath $LocalOutputPath -Verbose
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

### -ExportPath
The Databricks folder to export, for example /Shared or /Users/simon@datathirst.net/myfolder - must start with /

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

### -LocalOutputPath
Path to your repo/local you would like to export the scripts to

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

### -Format
Defaults to SOURCE.
Options DBC, HTML, JUPYTER

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: SOURCE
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
