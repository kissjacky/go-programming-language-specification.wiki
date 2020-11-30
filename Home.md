# 简介
> This is a reference manual for the Go programming language. For more information and other documents, see golang.org.

这是GO语言参考手册。更多信息及文档，请访问golang.org。


> Go is a general-purpose language designed with systems programming in mind. It is strongly typed and garbage-collected and has explicit support for concurrent programming. Programs are constructed from packages, whose properties allow efficient management of dependencies.

Go是一种通用语言，它被设计时将系统编程铭记于心。Go是强类型且有垃圾回收机制，显式支持并发编程。代码以包的形式组织，包的属性允许高效地组织依赖关系。


> The grammar is compact and simple to parse, allowing for easy analysis by automatic tools such as integrated development environments.

语法紧凑且易于解析，可通过集成开发环境等自动工具轻松进行分析。


# 符号表示法
> The syntax is specified using Extended Backus-Naur Form (EBNF):

语法以EBNF来说明：

> Production  = production_name "=" [ Expression ] "." .
>
> Expression  = Alternative { "|" Alternative } .
>
> Alternative = Term { Term } .
>
> Term        = production_name | token [ "…" token ] | Group | Option | Repetition .
>
> Group       = "(" Expression ")" .
>
> Option      = "[" Expression "]" .
>
> Repetition  = "{" Expression "}" .

> Productions are expressions constructed from terms and the following operators, in increasing precedence:

Productions是由terms和以下运算符构成的表达式，其优先级递增：
>|   alternation
>
>()  grouping
>
>[]  option (0 or 1 times)
>
>{}  repetition (0 to n times)

> Lower-case production names are used to identify lexical tokens. Non-terminals are in CamelCase. Lexical tokens are enclosed in double quotes "" or back quotes \`\`.

小写production名称用于标识词法tokens。非终结符一般用驼峰式命名。 词法token用双引号“”或反引号\`\`括起来。


> The form a … b represents the set of characters from a through b as alternatives. The horizontal ellipsis … is also used elsewhere in the spec to informally denote various enumerations or code snippets that are not further specified. The character … (as opposed to the three characters ...) is not a token of the Go language.

a … b这种形式代表的是从a到b可选的字符集合。省略号…在本规范中也用于某些处的表示不完全枚举或是不再详细列出的代码分片。 字符…(不同于三个字符的...)，它不是 Go 语言的一个词法单元/符号。


# 源代码表示
> Source code is Unicode text encoded in UTF-8. The text is not canonicalized, so a single accented code point is distinct from the same character constructed from combining an accent and a letter; those are treated as two code points. For simplicity, this document will use the unqualified term character to refer to a Unicode code point in the source text.

源文件是用UTF-8编码的 Unicode 文本。文本并不是规范化的，所以，一个字符与相同的加重音字符的码点不同，被认为两个字符。 为了简化，本文档使用了并不是很规范的字符术语来指代源文本中的一个Unicode码点。

> Each code point is distinct; for instance, upper and lower case letters are different characters.

每一个代码点都应该进行区分，比如说，大写字母和小写字母就是不同的字符。

> Implementation restriction: For compatibility with other tools, a compiler may disallow the NUL character (U+0000) in the source text.

实现限制: 为了和其他的工具兼容，一个编译器不允许在源文本中出现 NUL 字符(U+0000)。

> Implementation restriction: For compatibility with other tools, a compiler may ignore a UTF-8-encoded byte order mark (U+FEFF) if it is the first Unicode code point in the source text. A byte order mark may be disallowed anywhere else in the source.

实现限制: 为了和其他的工具兼容，对于UTF8编码的字节序标识(U+FEFF)，如果存在，它只允许存在于源文件的第一个Unicode码点（且编译器应忽略它），不允许在其他位置出现。

## 字符

> The following terms are used to denote specific Unicode character classes:

以下指定特定的Unicode字符类：

> `newline        = /* the Unicode code point U+000A */ .`
>
> `unicode_char   = /* an arbitrary Unicode code point except newline */ .`
>
> `unicode_letter = /* a Unicode code point classified as "Letter" */ .`
>
> `unicode_digit  = /* a Unicode code point classified as "Number, decimal digit" */ .`

> In The Unicode Standard 8.0, Section 4.5 "General Category" defines a set of character categories. Go treats all characters in any of the Letter categories Lu, Ll, Lt, Lm, or Lo as Unicode letters, and those in the Number category Nd as Unicode digits.

在Unicode 标准 8.0中， 4.5 章节 "通用分类" 定义了一系列的分类。Go 会认为在这些分类中的 Lu， Ll， Lt， Lm， or Lo 是 Unicode 字符， Nd 是 Unicode 数字。

## 字母和数字
下划线_ (U+005F) 被认定为一个字母。
> `letter        = unicode_letter | "_" .`
>
> `decimal_digit = "0" … "9" .`
>
> `binary_digit  = "0" | "1" .`
>
> `octal_digit   = "0" … "7" .`
>
> `hex_digit     = "0" … "9" | "A" … "F" | "a" … "f" .`

# 词法元素
## 注释
注释作为程序文档，有两种形式：
1. 行注释从两斜杠//开始到这一行结束。
2. 通用注释(块注释)从/*开始到*/结束。
> A comment cannot start inside a rune or string literal, or inside a comment. A general comment containing no newlines acts like a space. Any other comment acts like a newline.

不能在rune或string字面量或一个注释中嵌套一个注释。块注释中如果有行注释的话，那么它像是换行；其他情况下，它像是空白。

## 词法单元/符号
> Tokens form the vocabulary of the Go language. There are four classes: identifiers, keywords, operators and punctuation, and literals. White space, formed from spaces (U+0020), horizontal tabs (U+0009), carriage returns (U+000D), and newlines (U+000A), is ignored except as it separates tokens that would otherwise combine into a single token. Also, a newline or end of file may trigger the insertion of a semicolon. While breaking the input into tokens, the next token is the longest sequence of characters that form a valid token.

词法单元/符号是 Go 语言的词汇表。它们分为四类：标识符、关键字、操作符和分隔符、字面量。由空格 (U+0020)、水平制表符 (U+0009)、回车符(U+000D) 和换行符 (U+000A)所组成的空白除了可能是用于组成符号之外，其他的时候用作分隔符，在分析阶段会被忽略掉。 还有就是，换行符或是页面结束可能导致分号的插入。在将代码文本分割成符号的过程中，下一个符号应该是能组成一个合法符号的最长字符序列。
## 分号
正式语法使用分号";" 作为一些产生式的分隔符。 但是 Go 程序可以基于下面两条规则省略多数时候的分号：

1. 当输入文本在被拆成了记号的时候，在一些情况下分号会自动被插入非空白行的尾部的记号流中去，但是需要这一行的最后一个记号是： 
*  标识符
*  整数、 浮点数、 虚数、 分符，或是 字符串值
*  关键字 break、 continue、 fallthrough，或是 return
*  操作符和分隔符 ++、 --， )、 ]，或是 }
2. 为了允许复杂的语句能够挤在一行中，所以在")" or "}"前面的分号可能省略掉。

为了反映通常的使用习惯，本文档中的代码例子通常使用这些规则而省略了分号。

## 标识符