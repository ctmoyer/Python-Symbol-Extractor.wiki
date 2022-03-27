This project is part of a larger series of projects intended to facilitate better understanding of how our programs flow without needing to manually update documentation. 

The impetus is an upcoming refactoring project which is not well understood at a high level. Just to wrap out heads around this library, it would be helpful to get a dataset that represents the various definitions, usage, and general flow of data through our programs.

# Project Goals

The initial goal is to programmatically generate & associate metadata for the following programming structures:
- [ ] Function Signatures
- [ ] Function Definition events
- [ ] Function Calls
- [ ] Variable declaration events
- [ ] Variable Load events
- [ ] Class Signatures
- [ ] Class declarations
- [ ] Module Imports

This will enable future projects to leverage this dataset to create programmatic developer documentation for any Python library with source code available. 

# Planned Global Metadata

- [ ] Path to file & file name
- [ ] Parent programming structure
- [ ] Line numbers
- [ ] Event context (Load, Store, Delete)

# Planned Structure Specific Data

## Functions

- [ ] Arguments
- [ ] Return (Exists boolean, and optional typing)

## Variables

- [ ] Targets

## Imports

- [ ] Aliases
