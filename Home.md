[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
This `github` project defines formal and informal language specifications for
methods defined using Bali Assembly Language™ (Basm).  A method containing
assembly code is made up of instructions that can be assembled into bytecode
that then runs on the Bali Virtual Machine™ (BVM).

⚠️  Note, since Bali assembly code is generated from a compiler and is directly
assembled into bytecode, there is generally no need to be familiar with Bali
Assembly Language™.  However, the assembly language does appear in a compiled
type document and is useful when trying to debug higher level code.

From an informal perspective, this wiki provides a detailed [language
specification](Language-Specification) with examples of Bali assembly code.

From a programming perspective, this project provides the tools needed when
working with a
[formal language syntax](https://github.com/bali-nebula/go-assembly-language/blob/main/v3/syntax.cdsn):
 * abstract syntax trees
 * visitor pattern
 * parser
 * formatter

The following diagram demonstrates how the key components of this project
interact to parse, validate and format a document captured in a `*.basm` file:

![Instruction Reformatting](https://raw.githubusercontent.com/wiki/bali-nebula/go-assembly-language/docs/images/AssemblyReformatting.jpg)

### Under the Covers
The package structure for this `github` project is as follows:

![Package Structure](https://raw.githubusercontent.com/wiki/bali-nebula/go-assembly-language/docs/images/PackageModel.jpg)

The class model for the `grammar` package is:

![Grammar Package](https://raw.githubusercontent.com/wiki/bali-nebula/go-assembly-language/docs/images/GrammarClassModel.jpg)

And the default constructors and global functions for the `module` package are:

![Module Package](https://raw.githubusercontent.com/wiki/bali-nebula/go-assembly-language/docs/images/ModuleClassModel.jpg)

