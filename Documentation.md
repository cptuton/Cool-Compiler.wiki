__Group Members__
  * Michael Anderson
  * Elias Flores
  * Nathan Nguyen
  * Christian Tuton

#### Run Instructions
Instructions on how to run the current program. Instructions are in-order 

__Flags List__
Taken from main.cpp .
* Default: If given no flag assembly is generated to out.s 
* -s: Scans the test file and stops and prints the lexed symbols to the terminal
* -p: Scans and then Parses the test file and stops and prints the  parse tree to the terminal
* -t: Scans, Parses, Symbolizes the test file and stops and prints the symbol table to the terminal
* -i: Scans, Parses, Symbolizes, IR's the test file and stops and prints the IR to the terminal
* -I: Scans, Parses, Symbolizes, IR's the test file and stops and outputs IR to a file
* -r: Reads in an IR file and parses it to our IR rules
* -o: Scans, Parses, Symbolizes, IR transforms and outputs x86 assembly code to a specified filename
* -O: Scans, Parses, Symbolizes, IR and Optimizes the IR with constant propagation and folding given 1-2
* -h: Prints Usage

_Instruction List__
* 1. Run make in the terminal
* 2. Run ./coolcompiler -flag testfile.c  

#### Usage
To design and create a simple C style compiler using C++ aimed at compiling a subset of the C language. 
Respectively implementing the front, middle and back end of the compiler as the class advances.

Development of the compiler is intended to include the following baseline features.
With additional effort being required to implement extra features.
Lists may grow or shrink depending on the scope of class.

__Baseline Features__
  * Functions
  * Variables
  * While Loops
  * For Loops
  * Integers (64 Bit)
  * Arithmetic
  * Assignment
  * Conditional Expressions
  * If/Else Statments
  * Prefix Urnary operands
  * Returns
  * Additional Prefix Opperands (+=, -=, ++, --, etc.)

__Additional Future Potential Features__
  * Floats 
  * Breaks
  * Binary Operations
  * Switch Statements

A list of C style key words to be recognized in accordance to the simple C language. 
Will grow or shrink as necessary.

__Key Words__
  * int
  * bool
  * if
  * else
  * return
  * break
  * while
  * void
  * do
  * break
  * switch
  * do
  * goto
  * default
  * continue
  * case
  * string
  * float
  

#### Out Of Bounds
The following is a list of advanced features that scale past the intended scope of the class and as such will not be included in this project.
The list may grow or shrink depending on the current meta of the course.

__Not to be Implemented__
  * Pointers
  * Arrays
  * Compiler Preproccessing
  * Structures / Enumerators
  * Library Calls
  * Memory Allocation
  * Type Casting and Promotion
  * Type Specifiers
  * Strings

#### Current Limitations
The following is a list of features we decided a group to not implement or have not currently implemented into main

__Limitations List Not To Implement__
 * Initialization lists (int a, b, c; ) we only support single variable inits (int a;)
 * We only support prefix operations (++a) and do not support postfix such as (a++)
 * We can only support type INT and VOID for function definitions and only type INT for variable declarations
 * We use 64 bit architecture for assembly generation aka INT = 64 bits

__Limitation List To Implement__
 * Implement unit tests
 * Implement char, floats,
 * Switches and Break statements have not been handled in our IR 

#### Current Objective
Project milestone markers indicative of current progress of the project with relative start and completion dates with respect to fluid due dates.

__x86 Code Generation 4/8/2019 - 5/1/2019__
* Take the intermediate representation we generated from the previous assignment and potentially run constant propagation and constant folding 
* Next generate x86 code for the final assignment through register allocation etc.
* Default code generation to out.s when no flag given 

__Intermediate Representation: 3/4/2019 - 3/31/2019__
* Take the intermediate representation of the parse tree / AST and convert it into the custom designed IR indicative of 3-address style of IR that we are building too better result in optimizations and assembly translation and output said IR
* Currently implement a parser that transforms an IR into the previous state
* Optimize the IR through baseline constant propagation and if requested, constant folding

__Symbol Table: 2/13/2019 - 3/5/2019__
* Take our current parse tree and convert it to a full AST data structure which will encompass declaration scoping, etc.
* Each level of scope should have its own concurrent symbol table

__Parser: 1/30/2019 - 2/8/2019__
* Be able to plug in tokenized input into the parser program which will then follow the constructed grammar for this project and output a relative parse tree.
* Switched From LR(1) parsing algorithm to recursive descent parsing as of 2/6/2019
* Working through expressions and changing our parse tree print out representation to S-expressions for clear representation
* Added full handling of expressions

__Scanner: 1/23/2019 - 1/30/2019__
* Be able to read through a source string and tokenize each part.
* Added additional characters into the scanner as of 2/6/2019

__File Size: 1/16/2019 - 1/23/2019__
* Be able to read through a file and return its total character count.

#### Functions
A brief overview of implemented functions with their intended use and return

__filesize.cpp__
* Takes in filename after reading the user input flag -s filename.
* Scans file and returns the total character count of the input file.
* Has been merged into the main function

__scanner.cpp/token.cpp__
* Building upon the filesize program, this program scans a source string and creates a list of recognized tokens defined by token.h/.cpp .

__parser.cpp__
* Following the rules of our defined grammar (see below) this program parses a token list that the placeholder.c file scanner function tokenized to validate if this is a proper C program.

__statement.cpp/expression.cpp__
* Contains the classes needed for parse tree intermediate representation through pointers
* Named after what type of statement or expression they based on the current grammar 

__pprinter.cpp__
* The printer class that overrides each virtual visitor method defined both in expression.cpp and statement.cpp in order to print out the current data each of those classes contains
* Changed from impromptu level representation too S-expressions 2/13/2019
* Changed from S-expressions too AST representation 3/14/2019

__exceptions.cpp__
* The error handling class of type throw(error type)

__optIR.cpp__
* The file that handles constant propagation and constant folding optimization techniques discussed in class

__irep.cpp/irepvisit.cpp__
* These two files and their respective headers contain the different types of instructions and implement a visitor pattern for the AST to transform each expression/statement into its respective instruction
* Once the instruction is created a list of instructions pointers is maintained for ease of access and order maintaining

__irparser.cpp__
* This is our IR parser that implements a peg library to transform an input IR file and restructure our instruction classes etc.

__codegen.cpp__
* The x86 assembly code generation code that takes our IR and transforms it into appropriate assembly code that can be executed with gcc. 
* Register allocation is handled top down %r1 -> %r15

__symbol.cpp/symbolvisit.cpp__
* The files that construct the symbol table and run another layer of error checking through our symbol table (aka .. multiple declarations) via a visitor pattern
* The symbol table will later be maintained throughout our IR for optimizations

__main.cpp__
* The main file that takes in a user input flag (currently -sptiIroOh) 
* When given the flag it stops at their respective stages (scanning, parsing, symboTable, IR) and outputs them
* If not given a flag it defaults to outputting assembly to default file declared as out.s

#### Style Guide - Taken from README.md
For the most part we will following the kernel coding standards with some tweaks/emphasis:

  * We will be using 4-space tabs instead of 8
  * Function braces are on the same line as the funtion declaration
  * There should be no whitespace between a function call and its argument list
  * Conditional statements should have a space between the right most paranthesis and its brace
    (example: if (cond) {)
  * Else statements should be on the same line as the if's ending brace
  * Use include guards in header files instead of '#pragma once' since there __may__ be issues that arise from the #pragma directive
  * Include guards should be in all caps and be the same name as the file's name, suffixed with \_H
    (example for a file named scanner.h: SCANNER_H)
  * Function names and variables should be in camel case
  * If a function takes no arguments leaving the paranthesis blank is fine
  * Class names should be capitalized
  * Add debugging code with '#ifdefine DEBUG ... #endif' which can be controlled with the build system
  * Do not import a namespace with 'using' into the global scope
  * Create a comment header at the start of every source and header file, describing the name, authors, a description, and any bugs or todos if necessary
    (example:
```
    /* File: source.c
     * Authors: Member1, Member2
     * Description: Does a thing
     * Bugs: Everything
     * Todo: Something
     */
```
  * Create a comment block at the top of every function, describing Authors, a description, variable definitions if necessary, bugs and todos if necessary
  * Please make an attempt to comment your code in logically defined blocks, or specific lines if it is convulated.
  * // Comment like this. (It also looks nicer if the first capitalized)
  * Class prototypes should be declared in a header file and its implementation should be in a source file
)

#### Grammar
The following is the current subset of the C language grammar written in Backus-Naur Form (BNF) form that our group designed from the C- grammar.
This grammar may be subject to change if it is found there are signifcant flaws or ambiguity in its flow. 
```

<program> ::= <declList>
<declList> ::= <declList> <declaration> | <declaration>
<declaration> ::= <varDecl> | <function> | <funcProto>

--------------------------------------------------------------------------------



<varDecl> ::= <typeSpecifier> <varDecList>;
<typeSpecifier> ::= “int” | “char” | “float”
<varDecList> ::= <varDecList> “,” <varDecInit> | <varDecInit>
<varDecInit> ::= ID | ID “=” <simpleExpression>
--------------------------------------------------------------------------------

<function> ::= <funcDecl> <block>
<funcProto> ::= <funcDecl> “;”
<funcDecl> ::= <returnType> ID “(” <params> “)”
<returnType> ::= <typeSpecifier> | “void”
<params> ::= <paramList> | EPSILON | “void”
<paramList> ::= <paramList>, <typeSpecifier> ID | <typeSpecifier> “ID”

--------------------------------------------------------------------------------

<statementList> ::= <statementList> <statement> | <statement>
<statement> ::= <expressionStmt> | <block> | <selectionStmt> | 
<iterationStmt> | <returnStmt> | <breakStmt> | <function> | <gotoStmt> | 
<label> | <varDecl>

<returnStmt> ::= “return” <expressionStmt>
<block> ::= “{” <statementList> “}”
<breakStmt> ::= “break” “;”

<selectionStmt> ::= <ifStmt> | <switchStmt>
<ifStmt> ::= 
  “if” “(” <expressionList> “)” <statement>
| “if” “(” <expressionList> “)” <statement> “else” <statement>
<switchStmt> ::= “switch” “(” <expressionList> “)” “{” <caseList> “}”
<caseList> ::= EPSILON | <caseList> <caseStmt> | <caseStmt>
<caseStmt> ::= “case” <expression> “:” <statementList> 
   | “default” “:” <statementList> | <breakStmt>

<gotoStmt> ::= “goto” ID “;”
<label> ::= ID “:” 

--------------------------------------------------------------------------------

<expressionStmt> ::= <expressionList> “;” | “;”
<iterationStmt> ::= <whileStmt> | <forStmt>
<whileStmt> ::= “while” “(“ <expressionList> “)” <statement>
<forStmt> ::= “for” “(“ <expressionList>; <expressionList>; <expressionList> “)” <statement>

<expressionList> ::= <expressionList> “,” <expression> | <expression>
<expression> ::= ID = <expressionList> | ID += <expressionList> | ID −= <expressionList>
| ID ∗= <expressionList> | ID /= <expressionList> | <simpleExpression>

--------------------------------------------------------------------------------

<simpleExpression> ::= <simpleExpression> “||” <andExpr> | <andExpr>
<andExpr> ::= <andExpr> “&&” <bitOrExpr> | <bitOrExpr>
<bitOrExpr> ::= <bitOrExpr> “|” <bitXorExpr> | <bitXorExpr>
<bitXorExpr> ::= <bitXorExpr> “^” <bitAndExpr> | <bitAndExpr>
<bitAndExpr> ::= <bitAndExpr> “&” <relop1Expr> |<relop1Expr>
<relop1Expr> ::= <relop1Expr> <relop1> <relop2Expr> | <relop2Expr>
<relop1> ::= “==” | “!=”
<relop2Expr> ::= <relop2Expr> <relop2> <bitShiftExpr> | <bitShiftExpr>
<relop2> ::= “<” | “<=” | “>” | “>=”
<bitShiftExpr> ::= <bitShiftExpr> <bitShiftOp> <sumExpr> | <sumExpr>
<bitShiftOp> ::= “>>” | “<<”
<sumExpr> ::= <sumExpr> <sumop> <term> | <term>
<sumop> ::= “+” | “-”
<term> ::= <term> <mulop> <preUnaryExpr> | <preUnaryExpr>
<mulop> ::= ∗ | / | %
<preUnaryExpr> ::=
      “++” ID
    | “--” ID
    | <preUnaryExpr> <unaryop>
    | <postUnaryExpr>
<unaryop> ::= “+” | “-” | “!” | “~”
<postUnaryExpr> ::=
      ID “++”
    | ID “--”
    | <factor>
<factor> ::= <immutable> | ID | ID “(” <args> “)”

--------------------------------------------------------------------------------

<immutable> ::= ( <expressionList> ) | <constant> 
<args> ::= <expressionList> | EPSILON
<constant> ::= NUMCONST | FLOATCONST
```
#### Intermediate Representation
The following is the description of our intermediate representation which consists of seperate types of instructions that inherit from a base class. This was too add flexibility to our IR and not be sole reliant on the 3-address structure mentioned in the book. Instead we follow our base instructions with the 3-address style but built upon that too manage things like function declarations, calls, branching, loops and immediate values. The individual instruction types contain 1-2 container structures that are used to distinguish between registers, variables and immediate values. We check for label uniqueness and jump -> label scoping for appropriate label handling. We also needed a way to mark which variable declaration we are assigning too so we handle that by marking block statements with a scope and determining if there even is a variable declaration in that scope (aka a_0 is global and func(a)-> func(a_0) if its the only one in scope).The biggest limitation of our IR currently is the extra stuff (switch, char's, etc.). 

__Instruction Class__
* The parent class that every subclass builds upon

__Let Instructions__
* let container = value binary_op value, where value = immediate or container

__Variable Declaration Instructions__
* A separate instruction from assignment that allows shows the declaration and then the let instruction that assigns the previously made value stored in the last used register since it is bottom up

__Function Definition Instructions__ 
* function definitions (def @ fun_name (paramlist) -> list of container values)

__Function Call Instructions__
* function calls (call @ fun_name (arglist)) which are a list of containers, if calls are void nothing is captured else their output is captured to a register

__Branch Instructions__
* branches (if cond label1 label2),  for control flow and while loops where the label1 marks the end of the if cond else entire expression and the label2 marks the start of the else body with a jump instruction that marks when it goes to the end of running the if
* in while loops it determines the top label if the conditional is false it then goes to the end of the while loop marked by label 2 
* labels (label label_name)
* jumps (jump label_name)

__Assignment Instructions__
* Follow the 3-style address of assignment to registers and variables where you have at most 1 assignee operand and 2 source operands

__Return Instructions__
* returns (return value)

#### x86 Assembly Code 
We decided to simulate a 64 bit machine so since every operation is performed with 64 bit Integers, register allocation is handled from the top down so %r15 -> %r1. We use certain registers to handle value returns and basic commands movq, addq, divq, multq  
%RAX = Acts as an accumulator  
%RDX = As the divider register  
%RBP = Base pointer for the stack  
%RSP = Top of stack