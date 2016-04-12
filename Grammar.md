SEQSTATEMENTS -> STATEMENT {STATEMENT}

STATEMENT -> simpleSTATEMENT | compoundSTATEMENT

simpleSTATEMENT -> assignmentSTATEMENT | procedureSTATEMENT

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

IN_MODE -> "in"

OUT_MODE -> "out"