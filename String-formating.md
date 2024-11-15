# Definition

`String.format("%...", variable);`

Bei Mehrfachaufrufen ist auch folgendes möglich:
`String.format("%...%...", variable, variable);`

## Conversions

`String.format("%...b", variable);`
Zeigt den boolschen Wert des Arguments an.

***

`String.format("%...h", variable);`
Zeigt die binären Daten des Arguments als unsigned hexadezimalen Integer an.

***

`String.format("%...s", variable);`
Zeigt die default Umwandlung in einen String an. Bei einem "S" wird (wenn möglich) in uppercase geschrieben.

***

`String.format("%...d", variable);`
Zeigt eine Zahl als Dezimalzahl an.

***

`String.format("%...x", variable);`
Zeigt eine Zahl als Hexadezimale Zahl an.
`String.format("%#...x", variable);`
Die "#" als sog. "flag" sagt, dass vor die Zahl noch ein "0x" geschrieben wird.
Auch hier werden bei "X" die Buchstaben von "A" bis "F" in uppercase geschrieben.

***

`String.format("%...e", variable);`
Zeigt eine floating point Zahl mit wissenschaftlicher Notation an. Mit "#" als flag kann man ein dezimalpunkt forcen, auch wenn die Zahl normalerweise keinen hat.

***

`String.format("%...f", variable);`
Zeigt eine floating point Zahl an.

***

`String.format("%...a", variable);`
Zeigt eine hexadezimale floating point Zahl an.

## Flags

`String.format("%+...s", variable);`
"+" sagt, dass positive Zahlen auch immer ihr Vorzeichen anzeigen sollen.

`String.format("%-...s", variable);`
"-" macht den Output linksbündig.

`String.format("%0...s", variable);`
"0" macht, dass alle Spaces auf der linken Seite des Strings mit Nullen aufgefüllt werden.

`String.format("%2$...%1$...", variable1, variable2);`
"1$" sagt, dass an dieser Stelle das erste Argument("variable1") eingesetzt werden soll. Bei "2$" entsprechend "variable2"

`String.format("%20.2s", variable);`
".2" sagt aus, dass es 2 Nachkommastellen geben soll.
"20" sagt aus, dass die Zahl mit einer minimalen Länge von 20 Stellen formatiert werden soll. Wenn die Zahl nicht so lang ist, dann wird der Rest mit Leerzeichen ausgefüllt.