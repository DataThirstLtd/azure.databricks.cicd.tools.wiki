---
external help file: azure.databricks.cicd.tools-help.xml
Module Name: azure.databricks.cicd.tools
online version:
schema: 2.0.0
---

# Add-DatabricksDBFSFolder

## SYNOPSIS
MKDir in DBFS

## SYNTAX

```
Add-DatabricksDBFSFolder [[-BearerToken] <String>] [[-Region] <String>] [-FolderPath] <String>
 [<CommonParameters>]
```

## DESCRIPTION
Create a new folder in DBFS.
Will do nothing if it already exists.

## EXAMPLES

### EXAMPLE 1
```
Add-DatabricksLibrary -BearerToken $BearerToken -Region $Region -FolderPath /test
```

Creates a folder called "test" off root.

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

### -FolderPath
Folder path to create.
Must be from root so starts with /.
Will create full path if parent does not exist.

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
Author: Simon D'Morias / Data Thirst Ltd

## RELATED LINKS
