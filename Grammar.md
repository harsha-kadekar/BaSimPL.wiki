program -> topLevelDeclarations*

topLevelDeclaration -> functionDecl | GlobalDataDecl | globalAssignment | globalPushStatement | globalPopStatement | globalStackEmptyStatement

GlobalDecl -> TYPE_DECL declList SEMICOLON

DataDecl -> TYPE_DECL declList SEMI_COLON

functionDecl -> FUNCT_DEF funcReturnType ID OPEN_BRACE PARAMETER_LIST CLOSE_BRACE funBlock

funReturnType -> VOID | INT_TYPE

declList -> ID { COMA ID }

funBlock -> SEG_OPEN declRegion SEQSTATMENTS SEG_CLOSE

declRegion -> DataDecl*

globalAssignment -> ID ASSIGN_OPERATOR INT SEMI_COLON

PARAMETER_LIST -> TYPE_DECL ID { COMA TYPE_DECL ID }

TYPE_DECL -> INT_TYPE | STACK_TYPE

SEQSTATEMENTS -> STATEMENT {STATEMENT}

STATEMENT -> simpleSTATEMENT | compoundSTATEMENT

simpleSTATEMENT -> assignmentSTATEMENT | procedureSTATEMENT | returnStatement | pushStatement | popStatement | stackemptyStatement

returnStatement -> FUN_RETURN ReturnValue SEMI_COLON

ReturnValue -> ID | INT | NULL

compoundSTATEMENT -> ifSTATEMENT | whileSTATEMENT

assignmentSTATEMENT -> ID ASSIGNT_OPERATOR expression SEMI_COLON

ifSTATEMENT -> IF OPEN_BRACE expression CLOSE_BRACE SEG_OPEN SEQSTATEMENTS SEG_CLOSE {ELSE SEG_OPEN SEQSTATEMENTS SEG_CLOSE}

whileSTATEMENT -> WHILE OPEN_BRACE expression CLOSE_BRACE SEG_OPEN SEQSTATEMENTS SEG_CLOSE

Expression -> bterm [ OR_OPR bterm]*

bterm -> notfactor [AND_OPR notfactor]*

notfactor -> [NOT] bfactor

bfactor -> INT | ID | relation

relation -> simpleExpression { relationalOperator simpleExpression}

simpleExpression -> term { ADDSUB_OPERATOR term}

term -> factor { MULDIV_OPERATOR factor}

factor -> OPEN_BRACE simpleExpression CLOSE_BRACE | ID | INT | procedureSTATEMENT

ADDSUB_OPEATOR -> ADD_OPERATOR | SUB_OPERATOR

MULDIV_OPERATOR -> MUL_OPERATOR | DIV_OPERATOR

relationalOperator ->  EQUALS | GREATER | LESSER | GREATEREQUAL | LESSEREQUAL | NOTEQUAL

INT -> [0-9]{[0-9]}

ID -> [a-zA-Z]{[a-zA-Z0-9_]}

OPEN_BRACE -> "("

CLOSE_BRACE -> ")"

SEG_OPEN -> "{"

SEG_CLOSE -> "}"

IF -> "if"

ELSE -> "else"

WHILE -> "while"

ADD_OPERATOR -> "+"

SUB_OPERATOR -> "-"

MUL_OPERATOR -> "*"

DIV_OPERATOR -> "/"

ASSIGNT_OPERATOR -> "=="

EQUALS -> "="

SEMI_COLON -> ";"

FUNCT_DEF -> "funct"

VOID -> "void"

INT_TYPE -> "int"

COMMA -> ","

FUN_RETURN -> "return"

pushStatement -> ID PUSH EXPRESSION SEMICOLON

popStatement -> ID POP ID SEMICOLON

emptyStatement -> ID EMPTY ID SEMICOLON

PUSH -> "push"

POP -> "pop"

EMPTY -> "empty"

globalPushStatement -> ID PUSH EXPRESSION SEMICOLON

globalPopStatement -> ID POP ID SEMICOLON

globalEmptyStatement -> ID EMPTY ID SEMICOLON