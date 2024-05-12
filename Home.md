# Welcome to the schemToTypes wiki!

![image](https://github.com/TheAPIguys/schemToTypes/assets/117316153/951f35c6-1859-41de-9e4f-66bc8d00bb6d)

![image](https://github.com/TheAPIguys/schemToTypes/assets/117316153/c629a9a1-c508-4970-b41f-e91506ba8c70)

SchemToTypes is a command-line interface (CLI) tool that converts API JSON/YAML schema into types for Go or TypeScript.

## Features

- Convert API JSON/YAML schema into Go types
- Convert API JSON/YAML schema into TypeScript types

## Installation

To install schemToTypes cli if you have golang in your system you can run the following command:

```bash
go install https://github.com/TheAPIguys/schemToTypes
```

## Usage

```bash
schemToTypes go -f schema.json -n myTypes 
```

```bash
schemToTypes ts -f schema.json -n myTypes 

```

```bash	
schemToTypes help
```

```bash	
schemToTypes 
```
alone command is a guided to the usage of the tool