# Design

The library is designed to express Bots as a composition
of features. An ideal bot should look something like this:

```scala
class MyAwesomeBot
  // Bot structure
  extends TelegramBot
  with Polling // Webhook
  with Declarative
  with Commands
  with RegexCommands

  // Custom extensions
  with DatabaseStuff
  with AwesomeCommands
  with MoreAwesomeCommands
  with AwesomeInlineQueries
  with PaymentsProcessor
  
  // Extras 
  with AccessControl
  with UpdateLogger
  with AsyncUpdates {
  
  lazy val token = Properties
    .envOrNone("BOT_TOKEN")
    .getOrElse(Source.fromFile("bot.token").getLines().mkString)
}
```  

## Core
The library core [BotBase]() exposes methods to receive all 
kind of events from Telegram (messages, inline queries...).
All receiver methods from core start with receive*.
 e.g. receiveUpdate, receiveMessage ...
 
The cake pattern provides an elegant way to compose 
 different functionalities. e.g. AccessControl trait

```scala
trait AccessControl extends BotBase {
  override def receiveMessage(msg: Message) {
    if (isAuthenticated(msg.from))
      // Pass to the upper level
      super.receiveMessage(msg)
    else {
      request(SendMessage(msg.source,
        "You must /login first."))
    }
  }
}
```

## Declarative Interface
On top of the stackable core [TelegramBot4s] offers a 
declarative interface.

All declarative action methods start with _on*_ for actions.
e.g onMessage, onUpdate ...

```scala
onMessage { implicit msg =>
  reply("Hello")
}
```



```scala
when(onCommand('secret), isSenderAuthenticated) {
  implicit msg =>
    reply("42")
}
```

Or to provide an error message:

```scala
whenOrElse(onCommand('secret), isSenderAuthenticated) {
  implicit msg =>
    reply("42")
} /* or else */ {
  reply("You must /login first")(_)
}
```

Declarative interfaces are encapsulated, e.g. 
Messages, Callbacks, Payments, Updates, InlineQueries ...
To mix them all just mix [Declarative].