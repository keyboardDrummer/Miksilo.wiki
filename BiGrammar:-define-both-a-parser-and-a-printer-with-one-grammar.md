# Basics

BiGrammar is a DSL that allows the user to define both a parser and a pretty printer at the same time. Operators and methods in BiGrammar will often have an effect on both the parser and the printer, both can sometimes influence only one of both.

Here follows an example of a small piece of grammar defined using BiGrammar:

```Scala
val expression = integer | expression <~ "+" ~~ expression
val statement = new Labelled("statement")
val _while = 
  "while" ~> expression.inParenthesis <~ "{" %
  statement.manyVertical.indent(2) <%
  "{"
statement.addOption(_while)
val assignment = identifier <~ "=" ~~ expression
statement.addOption(assignment)
```

The operators have the following meaning. 
- `~` is horizontal separation, while `~~` is the same but with a space in between when printing. 
- `%` is used for vertical separation.
- The `<` and `>` symbols can be added to the end of existing operators to create a variation, `<` means ignore the result of the grammar to the right, so `a ~< b` means `a` left of `b`, but ignore the result of `b` when parsing.
- `indent` indents the grammar on which it is applied, but only when printing.

# Whole language grammar transformations

# Two-dimensional text