Examples
Given the string foobarbarfoo:

bar(?=bar)     finds the 1st bar ("bar" which has "bar" after it)
bar(?!bar)     finds the 2nd bar ("bar" which does not have "bar" after it)
(?<=foo)bar    finds the 1st bar ("bar" which has "foo" before it)
(?<!foo)bar    finds the 2nd bar ("bar" which does not have "foo" before it)
You can also combine them:

(?<=foo)bar(?=bar)    finds the 1st bar ("bar" with "foo" before it and "bar" after it)
Definitions
Look ahead positive (?=)
Find expression A where expression B follows:

A(?=B)
Look ahead negative (?!)
Find expression A where expression B does not follow:

A(?!B)
Look behind positive (?<=)
Find expression A where expression B precedes:

(?<=B)A
Look behind negative (?<!)
Find expression A where expression B does not precede:

(?<!B)A


Eteenpäin katsova
```regex
(?<!a)b
```

Taaksepäin katsova
```regex
 (?<!text)
```

Hetujen etsiminen R:ssä
```r
(?:(?<=^)|(?<=[^\d]))[0-9]{6,6}[A-][0-9]{3,3}[0-9A-Z](?:(?=[^0-9A-Za-z])|(?=$))
```

```
POSIX class	similar to	meaning
[:upper:]	[A-Z]	uppercase letters
[:lower:]	[a-z]	lowercase letters
[:alpha:]	[A-Za-z]	upper- and lowercase letters
[:digit:]	[0-9]	digits
[:xdigit:]	[0-9A-Fa-f]	hexadecimal digits
[:alnum:]	[A-Za-z0-9]	digits, upper- and lowercase letters
[:punct:]		punctuation (all graphic characters except letters and digits)
[:blank:]	[ \t]	space and TAB characters only
[:space:]	[ \t\n\r\f\v]	blank (whitespace) characters
[:cntrl:]		control characters
[:graph:]	[^ [:cntrl:]]	graphic characters (all characters which have graphic representation)
[:print:]	[[:graph:] ]	graphic characters and space
[:word:]	[[:alnum:]_]	Alphanumeric characters with underscore character _, meaning alnum + _. It is a bash specific character class.
```