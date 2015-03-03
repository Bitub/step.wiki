# DRAFT

# STEP Part 21 (ISO 10303-21)
STEP is the specification of the exchange structure syntax and the specification defines the mapping from an EXPRESS schema onto this structure.

## Scope
The scope of the specification is to give an exchange format in a clear text encoding which let you map any EXPRESS schema onto the exchange structure syntax.

## Normative References
* ISO 8601:2000 for representation of dates and times
* ISO/IEC 8859 for the latin alphabet
* ISO 10303-11 EXPRESS language reference manual

## Terms, Definitions and Abbreviations

Defined in ISO 10303-11:
* complex entity instance
* data type
* entity
* partial complex entity instance
* simple entity instance
* token

Defined through ISO 8859-1 G(02/00) - G(07/14):
* basic alphabet

Defined through ISO 10303-21:
* clear text encoding:

> The encoding of information, using a sequence of codes for characters in the basic alphabet.

* control directive:

> A sequence of characters in the basic alphabet.

* keyword:

> A special sequence of characters identifying an entity or a defined type in the exchange structure.

* section:

> A collection of data of the same functional category of information.

* sequential file:

> A file text that can only be accessed in a sequential manner.

* token seperator:

> A sequence of one or more 8-bit bytes that seperate any two tokens.

## Exchange Structure Fundamental Concepts And Assumptions
The exchange structure is a unambigous context-free grammar expressed in Wirth Syntax Notation (WSN).

### Conformance
There are two conformance level for the exchange structure.
* syntactical conformance level
* schema conformance level

The syntactcal conformance level is defined in ISO 10303-21 itself and the schema conformance level is given if the entity representaion of the schema defined in the header section is given and the mapping requirements specified in ISO10303-21 is satisfied.

## Formal Definition
### Basic Alphabet Definition
The characters G(02/00) to G(07/14) of the ISO 8859-1 specification form the basic alphabet.
These are the 8-bit bytes with the decimal values 32 to 126. 

G(x/y) means the character at position 16 * x + y.
(TODO: add image of table)

### Exchange Structure

The exchange structure is a sequential file using clear text encoding and consist of at least two sections:
* header section
* one or more data sections

The header section provides information about the exchange structure itself and the data section about the data to be transferred.

The exchange structure is a stream of 8-bit bytes encoded as graphical representations of the basic alphabet. These characters are collected into tokens, which are seperated by token seperators. The exchange structure is a sequence of these tokens and token seperators.

### Token Seperators
The following are token seperators and appear between terminals and non-terminals.
* space (the only whitespace character within basic alphabet)
* print control directives
* comments

Any number of token seperators are possible, but they shall not appear in token. Exceptions are explicit print control directives within binaries and strings. Line feed and carriage return are permitted within the exchange structure as there not part of the basic alphabet. Line breaks are allowed everywhere in the exchange structure and also within tokens.

Comments are encoded as `/* ... */` and can contain any number of characters of the basic alphabet. Comments can not be nested.

## Tokens
Tokens can be one of:
* special tokens
* keywords
* simple data types

### Special Tokens
Special Tokens are:
* ISO-10303-21; opens the exchange structure
* END-ISO-10303-21; closes the exchange structure
* HEADER; opens the header section
* ENDSEC; closes the header ord data section
* DATA opens the data section
* $ values which are not provided
* * values which can be derived
* ; ( ) , / for punctuation

### Keywords
Keywords indicating an entity or a defined type. They consist of capital letters, digits, low lines and an optional explanation mark as first character. The explanation mark is for diferenciating user defined keywords from schema defined ones.

    !USER_DEFINED_KEYWORD_NO_123

    SCHMEMA_DEFINED_KEYWORD

### Simple Data Types
* Integer
* Real
* String
* Entity Instance Name
* Enumeration
* Binary

#### Integer
An Integer is a sequence of one or more digits optionally preceeded by a sign (+ or -). It is expressed in base 10 and if the integer has no sign its meant to be positive. Also the integer can be zero filled from the right.

    +12
    -12
    12
    0012

> INTEGER = [SIGN] DIGIT {DIGIT} .

#### Real
A Real has a decimal mantissa followed by an optional decimal exponent. The decimal mantissa consists of an optional sign plus one or more digits followed by a `.` preceeded by zero or more digits. The exponent consists of an capital letter `E` followed by an optional sign and one or more digits.

    +0.0E0
    -0.0E-0
    1.5
    -32.178E+02
    0.25E8
    0.E25
    2.
    5.0
    
> REAL = [SIGN] DIGIT {DIGIT} "." {DIGIT} [ "E" [SIGN] DIGIT {DIGIT} ] .

#### String
Strings are starting with `'` followed by zero or more 8-bit bytes and ending with `'`. The empty string is encoded as `''`. Inside a string an `'` is encoded as `\'` and a `\` as `\\`. The bytes inside a string are the characters of the basic alphabet.

All other characters should be encoded using hexadecimal digits as described below.

Will follow...

#### Entity Instance Name
An entity instance name consists of an number sign `#` followed by an unsigned integer, which itself consists of one ore more digits. One of these digits must be non zero and leading zeros are irrelevant.

    #12
    #023

> ENTITY_INSTANCE_NAME = "#" DIGIT {DIGIT} .

#### Enumeration
An enumaration consist of digits and capital letters, starting with a captial letter. The enumartion is enclosed by full stops `.`.

    .STEEL.

> ENUMERATION = "." UPPER { UPPER | DIGIT } "." .

#### Binary
A binary is a sequence of `0`s and `1`s delimited by quotation marks `"`. The encoding of the binary consists of `k / 4 + 1` hexadecimal digits. The first digit is `n` followed by the hexadecimal digits representing the binary. 

     "0" is null or empty
     "30" is 0
     "31" is 1
     "23B" is 111011
     "092A" is 100100101010

> BINARY = """ ("0"|"1"|"2"|"3"|) {HEX} """ .

Its encoded by the following steps:

1. `p` = the number of counted bits 
2.  Determine `n` as between and including 0 and 3 so that `k = p + n` is a multiple of four
3. Left fill the binary with `n` zeros
4. Devide into groups of 4 bits
5. Precede the sequence with a 4-bit representation of `n`
6. If decimal of 4-bit group is 9 or less, add 48 to decimal else if greater 9 add 55 to decimal and create 8-bit byte

## Structured Data Types
A structured data type can only be a LIST containing a sequence of PARAMETERs seperated by comma `,` or being empty. The LIST begins with a left paranthesis `(` and ends with a right paranthesis `)` and can be nested. 

    (1,2,8,3,4,2,5)
    ('HELLO','WORLD')
    ((1.1,1.3,1.5),(1.8,2.1,2.4))
    ((1.1,1.3,1.5)())

> LIST = "(" [ PARAMETER  { "," PARAMETER } ] ")" .

> PARAMETER = TYPED_PARAMETER | UNTYPED_PARAMETER | OMITTED_PARAMETER .

> TYPED_PARAMETER = KEYWORD "(" PARAMETER ")" .

> UNTYPED_PARAMETER  = "$" | INTEGER | REAL | STRING | ENTITY_INSTANCE_NAME | ENUMERATION | BINARY | LIST .

> OMITTED_PARAMETER = "*" .

The PARAMETERs could be:
* simple type encoding (integer, real, string, etc.)
* special token `$`
* typed parameter **as instance of a SELECT type **
* LIST for nested structures

## Header Section
The header section must be in every exchange structure and holds information for the entire exchange structure. It begins with the special token `HEADER;` and ends with `ENDSEC;`.

> HEADER_SECTION = "HEADER;" HEADER_ENTITY HEADER_ENTITY HEADER_ENTITY [HEADER_ENTITY_LIST] "ENDSEC;" .

> HEADER_ENTITY_LIST = HEADER_ENTITY { HEADER_ENTITY } .

### Header Section Entities
The following header entities must be contained in the exchange structure once each and in the given order.
* file_description
* file_name
* file_schema

After these instances the following header entities may appear.
* file_population
* section_language
* section_context

In addition, user defined header section may be appended to the end. Each of the entity names of the header section maps to the KEYWORD of the HEADER_ENTITY production.

> HEADER_ENTITY = KEYWORD "(" [ PARAMETER_LIST ] ")" ";" .

### Header Section Schema
#### File Description
The `file_description` header entity describes the version of STEP used to transfer data. It has two attributes `description` (LIST) and `implementation_level` (STRING). The description contains information about the exchanged content. The implementaion level has the structure `v;cc` where v is the version number of STEP and cc is the encoding of the conformance class. The versions are `2` or `3`. The conformance class indicates if restrictions are made on the encoding of the exchange structure.

If the implementation level is `'2:1'` (like in the IFC specification) or `'2:2'` the following restrictions are made:
* There is only one data section and the data section is not followed by a parameter list
* The header section do not contain the entities `file_population` `section_language` `section_context`
* no short name encoding for EXPRESS ENUMERATIONs

#### File Name
The `file_name` contains human readable information about the exchange structure. The attributes are `name`, `time_stamp`, `author`, `organization`, `preprocessor_version`, `originating_system` and `authorization` in this order.

* **name** - name of exchange structure instance
* **timestamp** - date and timestamp when exchange structure was created
* **author** -  name and email adress of creator of exchange structure
* **organization** - group / organization assosciated with author
* **preprocessor version** - system used to create exchange structure (system product name & version)
* **originating system** - the system from which the data originated
* **authorization** - name and email adress of person who authorized sending of exchanges structure
