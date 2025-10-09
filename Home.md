<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
This `github` project defines formal and informal language specifications for
Bali Assembly Language™ (Basm).  Bali assembly code is made up of instructions
that can be assembled into bytecode that runs on the Bali Virtual Machine™ (BVM).

From a non-programming perspective, this wiki provides a detailed [language
specification](Language-Specification) with examples of Bali assembly code.

From a programming perspective, this project provides the normal tools needed
when working with a
[formal language syntax specification](https://github.com/bali-nebula/go-assembly-language/blob/main/v3/syntax.cdsn):
 * parser
 * formatter
 * abstract syntax trees
 * visitor pattern

The following diagram demonstrates how the key components of this project
interact to parse, validate and format a document captured in a `*.basm` file:

![Instruction Reformatting](https://raw.githubusercontent.com/wiki/bali-nebula/go-assembly-language/docs/images/AssemblyReformatting.jpg)

### Getting Started
Once you have defined a document in a `Instructions.basm` file, this project can be
used to parse, validate and reformat it.

Start with the following code to get going:
```go
import (
    uti "github.com/craterdog/go-missing-utilities/v7"
    doc "github.com/bali-nebula/go-assembly-language/v3"
)

// Read in the assembly code.
var filename = "./Assembly.basm"
var source = uti.ReadFile(filename)

// Parse the assembly code into its abstract syntax tree (AST).
var assembly = not.ParseSource(source)

// Validate the assembly code.
not.ValidateAssembly(assembly)

// Format the assembly code.
source = not.FormatAssembly(assembly)

// Write back out the canonically formatted assembly code.
uti.WriteFile(filename, source)
```

To view examples of assembly code defined using Bali Assembly Language™ click
on the links listed in the side bar in the upper right corner [↗️](Home) of this
page.

### Under the Covers
The package structure for this `github` project is as follows:

![Package Structure](https://raw.githubusercontent.com/wiki/bali-nebula/go-assembly-language/docs/images/PackageModel.jpg)

The class model for the `grammar` package is:

![Grammar Package](https://raw.githubusercontent.com/wiki/bali-nebula/go-assembly-language/docs/images/GrammarClassModel.jpg)

And the default constructors and global functions for the `module` package are:

![Module Package](https://raw.githubusercontent.com/wiki/bali-nebula/go-assembly-language/docs/images/ModuleClassModel.jpg)

