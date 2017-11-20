In [BiGrammar 2: modularity](https://github.com/keyboardDrummer/Blender/wiki/BiGrammar-2:-modularity) we showed some of the features of BiGrammar that enable modularity. In this article, we’ll demonstrate the extent of BiGrammar’s modularity by showing off delta’s that change the entire grammar of a language.

Our first case starts with a simple refactoring which reorders the members of a Java class, so that static fields are placed before instance fields. The problem is that this refactoring is incomplete: it only works on Java programs without comments. We'll demonstrate a series of three delta's that together enable the refactoring to accept Java block comments in the input program, and also to output them in the refactored program, in an way that matches with how we use comments.

Our input program for this case is the following:
```
class Example {
    int first;
    /* second is for XYZ */
    public static /* global state XOXO */ int second;
    /* third comes last */
    int third;
}
```
If we run our refactoring on this program, we get the following exception:
```
core.grammar.ParseException was thrown.
[5.5] failure: `}' expected but `/' found

    /* second is for XYZ */
    ^
```
We can allow comment parsing using a very simple delta, but to understand how that works first we need to see how whitespace parsing is defined in our example Java language. By default, languages in Blender define a grammar called `TriviaGrammar` that parses whitespace. Given a `Language`, we can use `import language.grammars._` to get a set of language specific parser combinators. These combinators, such as `~`, will use the language's `TriviaGrammar` as a separator for other grammars. Here is an example that defines part of the Java grammar used for our earlier program:
```
  override def transformGrammars(language: Language): Unit = {
    import language.grammars._

    val classMember = create(ClassMemberGrammar) //Create an empty named grammar, that we can modify in another delta.
    val nameGrammar = "class" ~~> identifier.as(ClassName)
    val membersGrammar = classMember.manyVertical.indent(4).as(Members)
    val classGrammar = packageGrammar % importsGrammar % 
      nameGrammar ~< "{" % membersGrammar %< "}" asLabelledNode Clazz
    find(BodyGrammar).inner = classGrammar //BodyGrammar is the file's top level grammar with a TriviaGrammar before and after it.
  }
```

'll solve this by adding the following delta to our refactoring:
```
object JavaStyleCommentsDelta extends DeltaWithGrammar {
  override def transformGrammars(grammars: LanguageGrammars, state: Language): Unit = {
    val commentGrammar = RegexGrammar("""(?s)/\*.*?\*/""".r)
    grammars.find(TriviaGrammar).addOption(getCommentGrammar)
  }
}
```
This delta works by taking the trivia grammar of the language, which consisted only of a whitespace parser, and adding a Java block comment parser to it. 

After reordering:
```
class Example {
    static int second;
    int first;
    int third;
}
```


Now we'll add two delta's to our refactoring that do the following, respectively:
1. Allow parsing Java style comments anywhere in the grammar.
2. Store the parsed comments in the AST, so that are part of the output.

This allow us to parse the following program:
```
class Example {
    int first;
    /* second is for XYZ */
    public static /* global state XOXO */ int second;
    /* third comes last */
    int third;
}

    val expectation =
      """class Example
        |{
        |    public static /* global state XOXO */ int second;
        |    /* second is for XYZ */
        |
        |    int first;
        |    /* third comes last */
        |
        |    int third;
        |}""".stripMargin
- For some comments, modify in which AST node they are stored, to more closely match how most programmers use comments.