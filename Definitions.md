# 言語定義

* modifier := ['public'|'private'|'protected'|'internal']
    - 修飾子。省かれた場合、常にpublic(要相談)

* namespace := 'namespace' identifier ':' [class]* 'end'

* class := [modifier]? ['static']? 'class' identifier ['extends'|'implements'] ':' [function]* 'end'

* member-variable := [modifier]? ['static']? ['val'|'var'] identifier ['=' [literal|identifier]]?

* function := [modifier]? ['static']? 'fun' identifier '->' identifier ':' [expression]* 'end'

* identifier := [a-zA-Z][a-zA-Z0-9]

* literal := [string|numeral]

* string := '"' [any string]* '"'
    - 文字列

* numeral := [0-9]*[.[0-9]*]?
    - 数列（float/int）