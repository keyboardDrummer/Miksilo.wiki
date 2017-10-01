```
object NameAndTypeDelta {
  val class = new Class("name" -> "Utf8Constant", "type" -> "TypeConstant")
}
def class = new Class("Name
```

```
object NameAndTypeDelta {
  object Clazz extends NodeClass
  object Name extends NodeField
  object Type extends NodeField

  implicit class NameAndType[T <: NodeLike](val node: T) extends NodeWrapper {
    assert(node.clazz == Clazz)

    def name: Utf8Constant[T] = new Utf8Constant(node(Name).asInstanceOf[Node])
    def name_(value: Utf8Constant[T]): Unit = node(Name) = value

    def _type: TypeConstant[T] = new TypeConstant(node(Name).asInstanceOf[Node])
    def _type_(value: TypeConstant[T]): Unit = node(Name) = value
  }  
}
```