<img src="https://craterdog.com/images/CraterDog.png" width="50%">

## Overview
Bali Assembly Language™ defines the Bali assembly instruction set that, when
assembled into bytecode, runs on the Bali Virtual Machine™ (BVM).  It is a
simple set of 10 instruction types which can be understood without requiring
a detailed understanding of computer architectures.

### Contents
This language specification is organized top-down starting with the definition
of assembly code and working through the instruction types.  Each section
provides a formal definition of the syntax rules for each instruction type as
well as an informal description of the instruction type along with some simple
examples.
 * [Assembly Code](#assembly-code)
 * [Note Instructions](#note-instructions)
 * [Skip Instructions](#skip-instructions)
 * [Jump Instructions](#jump-instructions)
 * [Push Instructions](#push-instructions)
 * [Pull Instructions](#pull-instructions)
 * [Load Instructions](#load-instructions)
 * [Save Instructions](#save-instructions)
 * [Drop Instructions](#drop-instructions)
 * [Call Instructions](#call-instructions)
 * [Send Instructions](#send-instructions)

### Conventions
We assume the following to be true:
 * Carriage returns ("\r") are a waste of space (sorry Microsoft®, but it's
 true).
 * Tabs ("\t") are confusing and have nonstandard widths which complicates
 formatting (sorry Google™, but it's also true).

Neither are allowed as "whitespace" characters in Bali Assembly Language™.  In
fact, the only allowed whitespace characters are the space (" ") and
end-of-line ("\n") characters. It's simple and consistent.

There are only a few notational conventions to be aware of when reading this
document.

All rule definitions and token regular expressions for the language grammar will
be shown using _Crater Dog Syntax Notation™_ (aka "CDSN") in quoted blocks with
a vertical line to the left of it like this:
>     $Assembly: Instruction+

There are three types of definitions to be aware of:
 * `MixedCase` - References a rule definition.
 * `lowercase` - References a token expression definition.
 * `ALLCAPS` - References an expression fragment definition.

Also, the following expression fragments are intrinsic to CDSN:
 * `ANY` - Represents any unicode character except end-of-line.
 * `EOL` - Represents an end-of-line character.
 * `CONTROL` - Represents any control character.
 * `DIGIT` - Represents any unicode digit.
 * `LOWER` - Represents any unicode lowercase character.
 * `UPPER` - Represents any unicode uppercase character.

For a full description of CDSN click
[here](https://github.com/craterdog/go-syntax-notation/blob/main/v7/syntax.cdsn).

All example components are either shown inline like `NOOP`, or as a sequence
of instructions like this:
```
1.1.ConditionClause:
PUSH ARGUMENT $list
JUMP TO 1.IfStatementDone ON EMPTY
```

And lastly, throughout this document we use the ⚠️  symbol to highlight important
concepts.

## Assembly Code
Bali assembly code is made up of a sequence of instructions.
>     $Assembly: Instruction+
>     
>     $Instruction: Prefix? Action

Each instruction is made up of an optional prefix followed by an action.

Assemblies can be parsed into their corresponding abstract syntax tree (AST) and
reformatted again with no loss of information (including notes) in the
round-trip lifecycle.

### Prefixes
A prefix is a unique label followed by a colon.
>     $Prefix: label ":"
>     
>     $label: (ORDINAL '.')+ IDENTIFIER
>     
>     $IDENTIFIER: (LOWER | UPPER) (DIGIT | LOWER | UPPER)*
>     
>     $ORDINAL: ['1'..'9'] DIGIT*

Prefixes are used to label the higher-level programming construct that is 
represented by the instructions following the prefix.  For example:
```
4.WithStatement:
LOAD VARIABLE $list
SEND $iterator TO COMPONENT
SAVE VARIABLE $iterator-2
```

### Actions
An action defines what an instruction does.
>     $Action:
>         Note
>         Skip
>         Jump
>         Push
>         Pull
>         Load
>         Save
>         Drop
>         Call
>         Send

## Note Instructions
The note instruction provides context about the instructions that follow it.
>     $Note: "NOTE" comment
>     
>     $comment: "--" ~[CONTROL]*

Here is an example showing some note instructions.
```
NOTE --Place the recipient and the index of its attribute on the stack.
PUSH ARGUMENT $target
PUSH LITERAL `$steps`
NOTE --Place an empty list on the stack.
CALL $list
NOTE --Assign the result as the value of the attribute.
CALL $setAttribute WITH 3 ARGUMENTS
PULL COMPONENT
```

⚠️  A note instruction does not affect the flow of an executing task.

## Skip Instructions
The skip instruction simply moves the program counter for the BVM to the next
instruction.
It is often used with a label as a landing spot for a jump instruction.
>     $Skip: "SKIP"

Here is an example showing a skip instruction.
```
4.ConditionRepeat:
JUMP TO 4.1.ConditionClause

4.WithStatementDone:
SKIP
```

## Jump Instructions
The jump instruction moves the program counter for the BVM to another
instruction based on an offset from the next instruction.  An optional condition
may be checked to determine whether or not the jump should occur.
>     $Jump: "JUMP" "TO" label Conditionally?
>     
>     $Conditionally: "ON" Condition
>     
>     $Condition:
>         "EMPTY"
>         "NONE"
>         "FALSE"

Here are examples of each jump instruction.
```
JUMP TO 2.1.ConditionClause
JUMP TO 3.2.ConditionRepeat ON EMPTY
JUMP TO 4.3.IfStatement ON NONE
JUMP TO 5.2.RepeatStatementDone ON FALSE
```

⚠️  Note that a skip instruction is really just a jump instruction with a zero
jump offset causing it to go to the next instruction.

## Push Instructions
The push instruction causes a component (or an exception handler address) to be
pushed onto the component (or the exception handler) stack.
>     $Push: "PUSH" Source
>     
>     $Source:
>         Handler
>         Literal
>         Constant
>         Argument
>     
>     $Handler: "HANDLER" label
>     
>     $Literal: "LITERAL" quoted
>     
>     $Constant: "CONSTANT" symbol
>     
>     $Argument: "ARGUMENT" symbol

Here are examples of each push instruction.
```
PUSH HANDLER 1.2.HandleException
PUSH LITERAL `true`
PUSH CONSTANT $pi
PUSH ARGUMENT $target
```

⚠️  The handler stack maintains the addresses of exception handlers to be tried
in the event an exception is thrown.

## Pull Instructions
The pull instruction causes the component (or the exception handler address)
that is currently on top of the component (or the exception handler) stack to be
pulled off and potentially used for a specific purpose.
>     $Pull: "PULL" Value
>     
>     $Value:
>         "HANDLER"
>         "COMPONENT"
>         "RESULT"
>         "EXCEPTION"

Here are examples of each pull instruction.
```
PULL HANDLER
PULL COMPONENT
PULL RESULT
PULL EXCEPTION
```

⚠️  When pulling a component off the component stack the component is simply
discarded.

## Load Instructions
The load instruction causes a component referenced by a symbol to be retrieved
from the BVM environment and loaded onto the component stack.
>     $Load: "LOAD" Component symbol
>     
>     $Component:
>         "VARIABLE"
>         "DOCUMENT"
>         "CONTRACT"
>         "MESSAGE"

Here are examples of each load instruction.
```
LOAD VARIABLE $index
LOAD DOCUMENT $citation
LOAD CONTRACT $name
LOAD MESSAGE $bag
```

⚠️  When loading a message from a bag the message is randomly selected from the
available messages currently in that bag.

## Save Instructions
The save instruction causes the component that is on top of the component stack
to be saved in the BVM environment and referenced by a symbol.
>     $Save: "SAVE" Component symbol
>     
>     $Component:
>         "VARIABLE"
>         "DOCUMENT"
>         "CONTRACT"
>         "MESSAGE"

Here are examples of each save instruction.
```
SAVE VARIABLE $list
SAVE DOCUMENT $citation
SAVE CONTRACT $name
SAVE MESSAGE $bag
```

⚠️  When saving a new contract the document that is on the top of the component
stack is digitally notarized turning it into a contract.

## Drop Instructions
The drop instruction causes a component referenced by a symbol to be dropped
from the BVM environment.
>     $Drop: "DROP" Component symbol
>     
>     $Component:
>         "VARIABLE"
>         "DOCUMENT"
>         "CONTRACT"
>         "MESSAGE"

Here are examples of each drop instruction.
```
DROP VARIABLE $draft
DROP DOCUMENT $citation
DROP CONTRACT $name
DROP MESSAGE $message
```

⚠️  Note, in the case of dropping a message from a global message bag, the name
of the bag is not specified since it is always one of the attributes of the
message itself.

## Call Instructions
The call instruction causes an intrinsic function to be executed by the BVM
using 0..3 components from the component stack as arguments.  The result of the
function call replaces the arguments on top of the component stack.
>     $Call: "CALL" symbol Cardinality?
>     
>     $Cardinality: "WITH" count "ARGUMENTS"
>     
>     $count: ['1'..'3']

Here are examples of each call instruction.
```
CALL $now
CALL $factorial WITH 1 ARGUMENTS
CALL $sum WITH 2 ARGUMENTS
CALL $setValue WITH 3 ARGUMENTS
```

⚠️  Note, the symbol must reference an instrinsic function.

## Send Instructions
The send instruction causes the BVM to create a new task context for a message
with optional arguments to be sent to a target component.  The new context is
either added to the top of the context stack if the target component is
currently on the component stack; or it is placed in the task bag to be handled
by a separate task if the target component is a document referenced by a
citation that is on top of the component stack.
>     $Send: "SEND" symbol "TO" Destination Parameterized?
>     
>     $Destination:
>         "COMPONENT"
>         "DOCUMENT"
>     
>     $Parameterized: "WITH" "ARGUMENTS"

Here are examples of each call instruction.
```
SEND $getAncestry TO COMPONENT
SEND $setParameter TO COMPONENT WITH ARGUMENTS
SEND $getKeys TO DOCUMENT
SEND $setAttribute TO DOCUMENT WITH ARGUMENTS
```

⚠️  A message that is sent to a document is processed asynchronously.
