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

The refactoring gives an error when run on this program, because it cannot parse the comments. We'll solve this by adding the following delta to our refactoring:

```
object JavaStyleCommentsDelta extends DeltaWithGrammar {
  override def transformGrammars(grammars: LanguageGrammars, state: Language): Unit = {
    val commentGrammar = RegexGrammar("""(?s)/\*.*?\*/""".r, verifyWhenPrinting = true)
    grammars.find(TriviaGrammar).addOption(getCommentGrammar)
  }
}
```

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