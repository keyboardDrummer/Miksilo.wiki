# Basics

BiGrammar is a DSL that allows the user to define both a parser and a pretty printer at the same time. Operators and methods in BiGrammar will often have an effect on both the parser and the printer, both can sometimes influence only one of both.

### Example
Here follows an example of a small piece of grammar defined using BiGrammar:

```Scala
"while" ~ expression.inParenthesis.as(Condition) ~~ "{" %
        statement.manyVertical.indent(2).as(Body) %<
        "}" asNode While
```
The grammars for `expression` and `statement` have been left out for brevity.

The operators have the following meaning:
- `~` is horizontal separation, while `~~` is the same but with a space in between when printing. 
- `%` is used for vertical separation.
- `as` binds the grammar to a field in the AST
- `asNode` binds the grammar to a node in the AST
- `indent` indents the grammar on which it is applied, but only when printing.

With the defined BiGrammar, we can parse the following ugly formatted program
```Java
while (i){
  i--; x += 2;
}
```

yielding this AST

```yml
Class: While
Condition: 
  Class: Variable
  Name: i
Body:
  - Class: Decrement
    Target: i
  - Class: PlusEquals
    Target: x
    Value: 
      Class: Constant
      Value: 2  
```
which can be pretty printed to
```Java
while(i) {
  i--;
  x += 2;
}
```

### Choice, ignore and value
Here is another example grammar:
```Scala
"yes" ~> value(true) | "no" ~> value(false)
```
- `|` is the choice operator. If the left grammar fails to parse/print, then the right grammar is used.
- The `<` and `>` symbols can be added to the end of existing operators to create a variation, `<` means ignore the result of the grammar to the right, so `a ~> b` means `a` left of `b`, but ignore the result of `a` when parsing.
- `value` has no effect on the syntax, it will produce a value when parsing and consume one while printing.

### Regex and map
Here is another example:
```scala
new RegexGrammar("""-?\d+""".r).map(
  afterParsing = (s: String) => Integer.parseInt(s), 
  beforePrinting =  (i: Int) => Some(i.toString)
)
```
- `RegexGrammar` turns a regular expression into a grammar
- `map` transforms the grammar's value using a bidirectional mapping. The argument `beforePrinting` returns an `Option` to allow printing to fail if the passed value does not belong to the grammar.

# Modularity
The #1 focus of Blender is to enable _modular_ language design. This section explains how BiGrammar supports that goal.

In the first example we introduced the `as` operator which binds a grammar to a field in the AST. This method of mapping a grammar to an AST, where the binding to a field is separate from the binding to a node, is a bit peculiar. In parsing, usually the sequence operator, `~` in our case, constructs tuples of values and at some point a mapping is used to transfer those tuples into an AST node, for example:
```Scala
(expression ~< "|" ~ expression).map(
      { case ~(left, right) => new Or(left, right) },
      (or: Or) => Some(~(or.left, or.right)))
```

Now suppose we want to transform this grammar, so that it allows using both `|` and `||` to indicate whether to evaluate the arguments lazily or strict. If we would do this from scratch, we could write:

```Scala
val strict = ("|" ~> value(false) | value(true))
val inner = expression ~< "|" ~ strict ~ expression
inner.map({ case ~(~(left, strict: Boolean), right) => Or(left, right, strict) },
          (or: Or) => Some(new ~(new ~(or.left, or.strict), or.right)))
```
Comparing both grammars, it's easy to see that transforming one into the other is difficult. There needs to be a transformation in multiple locations, one in the `inner` grammar, but also in both functions passed to `map`.

Now let's use the `as` and `asNode` style to bind our grammar to the AST. The initial grammar is
```Scala
val grammar = expression.as(Left) ~ "|" ~ expression.as(Right) asNode Or
```
which we can transform using
```Scala
val strict = ("|" ~> value(false) | value(true)).as(Strict)
grammar.findAs(Right).replace(original => strict ~ original)
```
to get the grammar with lazyness
```Scala
val grammar = expression.as(Left) ~< "|" ~ strict ~ expression.as(Right) asNode Or
```

# Whole language grammar transformations

# Two-dimensional text