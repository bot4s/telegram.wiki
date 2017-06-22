# Introduction

The library provides a type-safe, functional? facade to the Telegram Bot API.

Extending the library with custom extensions, e.g. adding actor-, distributed, monadic, reactive ... [BUZZWORD HERE](https://en.wikipedia.org/wiki/List_of_buzzwords#Science_and_technology) extension is pretty simple. The [core](https://github.com/mukel/telegrambot4s/blob/master/src/main/scala/info/mukel/telegrambot4s/api/BotBase.scala) is pristine and does not expose implementation details.