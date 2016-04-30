

The Developer Tool’s input language is defined by the following grammar (using antlr-style notation):

    appDescription : setupDescription dbDescription procedureList

    setupDescription : packageDescription  classDescription (importDescription)* dbNameDescription;
    packageDescription : 'package' STRING;
    classDescription : 'class' STRING;
    importDescription: 'import' STRING;
    dbNameDescription : 'database' STRING;


    dbDescription : tableDescription (tableDescription | joinDescription|addDescription|compareDescription)* ;
    tableDescription : 'table' ident  columnDescription columnDescription*;
    joinDescription : 'joinable' columnIdent columnIdent;
    addDescription : 'addable' columnIdent columnIdent;
    compareDescription : 'comparable' columnIdent columnIdent;
    columnDescription: 'column' ident ':' type ('::' encSys+)? ;

    procedureList : procedure*;
    procedure : procedureSignature procedureBody;
    procedureSignature : 'procedure' ident externalParameters;
    externalParameters : '(' ')' | '(' externalParameterPair (',' externalParameterPair)* ')';
    externalParameterPair : javaType ident ;
    procedureBody : '{' sqlContainer  inParamList? '}';
    sqlContainer : STRING ; 
    inParamList :  inParamDef+;
    inParamDef :  type ident '=' STRING;

    columnIdent : ident'.'ident;
    type : ID;
    javaType : ID ('.' ID)*;
    ident : ID;
    encSys : ID;
    ID : [a-zA-Z] [a-zA-Z0-9]* ;
    STRING: '"' .* '"' // simplified. Uses "" as escape sequence for " 