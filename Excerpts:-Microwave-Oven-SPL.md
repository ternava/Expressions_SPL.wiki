## Microwave Oven SPL

#### Excerpt 1: Display Language _variation point_
--
The realization of **Display Language** variation point of the [Microwave Oven SPL](https://github.com/ternava/Expressions_SPL/wiki/Feature-Models#3-microwave-oven-product-line).
```scala
import scala.collection.mutable.Map
```
The variation point:
```scala
sealed trait Language
```
The implemented variants:
```scala
case object English extends Language {
  val messages: Map[String, String] =
    Map("M01" -> //...)
}
case object French extends Language {
  val messages: Map[String, String] =
    Map("M01" -> //...)
}
case object Italian extends Language {
  val messages: Map[String, String] =
    Map("M01" -> //...)
}
case object German extends Language {
  val messages: Map[String, String] =
    Map("M01" -> //... )
}
case object Spanish extends Language {
  val messages: Map[String, String] =
    Map("M01" -> //...)
}

class LanguageFeature {
```
The _default_ variant:
```scala
  //The default variant of Language
  private var language: Language = English
```
```scala
  def chosen(lang: Language) = language = lang

  def displayMessage(msg: String) = language match {
    case English => English messages msg
    case French => French messages msg 
    case Italian => Italian messages msg 
    case German => German messages msg
    case Spanish => Spanish messages msg
  }
}
```