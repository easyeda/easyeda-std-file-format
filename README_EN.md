# EasyEDA Standard Edition File Format

## Introduction

EasyEDA Standard Edition (EasyEDA Std) uses an open JSON-based file format supporting schematics, PCB, symbol libraries, and footprint libraries. This repository provides complete format specification documents and example files.

## Documentation

- [Full Format Specification](easyeda-std-file-format-en.md)

## Document Types

| docType | Document Type |
|---------|--------------|
| 1 | Schematic |
| 2 | Schematic Symbol |
| 3 | PCB |
| 4 | PCB Footprint |
| 5 | Schematic Project (multi-sheet) |

## Example Files

The `example/` directory contains complete examples for each document type:

| File | Type |
|------|------|
| [easyeda-std-schematic-file-format-example.json](example/easyeda-std-schematic-file-format-example.json) | Schematic Project (docType: 5) |
| [easyeda-std-symbol-file-format-example.json](example/easyeda-std-symbol-file-format-example.json) | Schematic Symbol (docType: 2) |
| [easyeda-std-pcb-file-format-example.json](example/easyeda-std-pcb-file-format-example.json) | PCB (docType: 3) |
| [easyeda-std-footprint-file-format-example.json](example/easyeda-std-footprint-file-format-example.json) | PCB Footprint (docType: 4) |

## Format Overview

EasyEDA files are essentially JSON files that use special delimiters to compress shape attributes for smaller file size:

- `~` Separates attribute fields
- `` ` `` Separates custom attribute key-value pairs
- `^^` Joins compound shape segments (Pin, Netflag, PAD)
- `#@$` Joins shapes within Symbol/Footprint

## Related Links

- [EasyEDA](https://easyeda.com)
- [嘉立创EDA (Chinese)](https://lceda.cn)
