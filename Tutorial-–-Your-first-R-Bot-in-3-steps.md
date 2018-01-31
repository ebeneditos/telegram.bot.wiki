## Table of contents

- [Introduction](https://github.com/ebeneditos/telegram.ext/wiki/Tutorial-–-Your-first-R-Bot-in-3-steps#introduction)
- [Your first R Bot, step by step](https://github.com/ebeneditos/telegram.ext/wiki/Tutorial-–-Your-first-R-Bot-in-3-steps#your-first-r-bot-step-by-step)
	1. [Creating the `Updater` object](https://github.com/ebeneditos/telegram.ext/wiki/Tutorial-–-Your-first-R-Bot-in-3-steps#1-creating-the-updater-object)
	2. [The first function](https://github.com/ebeneditos/telegram.ext/wiki/Tutorial-–-Your-first-R-Bot-in-3-steps#2-the-first-function)
	3. [Starting the bot](https://github.com/ebeneditos/telegram.ext/wiki/Tutorial-–-Your-first-R-Bot-in-3-steps#3-starting-the-bot)
	4. [Adding text responses](https://github.com/ebeneditos/telegram.ext/wiki/Tutorial-–-Your-first-R-Bot-in-3-steps#4-adding-text-responses)
	5. [Developing functionalities](https://github.com/ebeneditos/telegram.ext/wiki/Tutorial-–-Your-first-R-Bot-in-3-steps#5-developing-functionalities)
- [Attribution](https://github.com/ebeneditos/telegram.ext/wiki/Tutorial-–-Your-first-R-Bot-in-3-steps#attribution)

## Introduction

The `telegram.ext` package is built on top of the pure API implementation. It provides an easy-to-use interface and takes some work off the programmer. It uses `telegram` package methods to connect to the API and is based on the `python-telegra-bot` library, using the nomenclature from its `telegram.ext` submodule. 

It consists of several `R6` classes, but the two most important ones are `Updater` and `Dispatcher`.

The `Updater` class continuously fetches new updates from Telegram and passes them on to the `Dispatcher` class. 
If you create an `Updater` object, it will create a `Dispatcher`. You can then register handlers of different types in the `Dispatcher`, which will sort the updates fetched by the `Updater` according to the handlers you registered, and deliver them to a callback function that you defined. Every handler is an instance of any subclass of the `Handler` class.

To begin, you'll need an Access Token. If you already read and followed [Introduction to the API](https://github.com/python-telegram-bot/python-telegram-bot/wiki/Introduction-to-the-API), you can use the one you generated then. If not: To generate an Access Token, you have to talk to [@BotFather](https://telegram.me/botfather) and follow a few simple steps (described [here](https://core.telegram.org/bots#6-botfather)). You should really read the introduction first, though.

## Your first R Bot, step by step

So, *let's get started!*

### 1. Creating the `Updater` object

First, you first must create an `Update` object. Replace `'TOKEN'` with your Bot's API token.

```r
library(telegram.ext)
updater <- Updater(token='TOKEN')
```

**Recommendation:** Following [Hadley's API
guidelines](http://github.com/hadley/httr/blob/master/vignettes/api-packages.Rmd#appendix-api-key-best-practices)
it's unsafe to type the `TOKEN` just in the R script. It's better to use
enviroment variables set in `.Renviron` file.

So let's say you have named your bot `RBot` (it's the first question
you answered to the *BotFather* when creating it); you can open the `.Renviron` file with the R commands:

```r
user_renviron <- path.expand(file.path("~", ".Renviron"))
file.edit(user_renviron) # Open with another text editor if this fails
```

And put the following line with
your `TOKEN` in your `.Renviron`:

```bash
R_TELEGRAM_BOT_RBot=TOKEN
```
If you follow the suggested `R_TELEGRAM_BOT_` prefix convention you'll be able
to use the `bot_token` function (otherwise you'll have to get
these variable from `Sys.getenv`).

After you've finished these steps **restart R** in order to have
working environment variables. You can then create the `Updater` object as:

```r
updater <- Updater(token = bot_token('RBot'))
```

**Recommendation 2:** For quicker access to the `Dispatcher` used by your `Updater`, you can introduce it locally:

```r
dispatcher <- updater$dispatcher
```

### 2. The first function

Now, you can define a function that should process a specific type of update:

```r
start <- function(bot, update){
	bot$sendMessage(chat_id = update$message$chat_id, text = "Hello Creator!")
}
```

The goal is to have this function called every time the Bot receives a Telegram message that contains the `/start` command.
To accomplish that, you can use a `CommandHandler` (one of the provided `Handler` subclasses) and register it in the dispatcher:

```r
start_handler <- CommandHandler('start', start)
dispatcher$add_handler(start_handler)
```

### 3. Starting the bot

And that's all you need. To start the bot, run:

```r
updater$start_polling()
```

Give it a try! Start a chat with your bot and issue the `/start` command - if all went right, it will reply.

### 4. Adding text responses

But our Bot can now only answer to the `/start` command. Let's add another handler that listens for regular messages.
Use the `MessageHandler`, another `Handler` subclass, to echo to all text messages:

```r
echo <- function(bot, update){
	bot$sendMessage(chat_id = update$message$chat_id, text = update$message$text)
}

echo_handler <- MessageHandler(echo, Filters$text)
dispatcher$add_handler(echo_handler)
```

**Note:** As soon as you add new handlers to `dispatcher`, they are in effect.

**Note:** The `Filters` object contains a number of functions that filter incoming messages for text, images, status updates and more.
Any message that returns `TRUE` for at least one of the filters passed to `MessageHandler` will be accepted.
You can also write your own filters if you want.

### 5. Developing functionalities

Let's add some actual functionality to your bot. We want to implement a `/caps` command that will take some text as an argument and reply to it in CAPS.
To make things easy, you can receive the arguments (as a `vector`, split on spaces) that were passed to a command in the callback function:

```r
caps <- function(bot, update, args){
	text_caps <- toupper(paste(args, collapse = ' '))
	bot$sendMessage(chat_id = update$message$chat_id, text = text_caps)
}

caps_handler <- CommandHandler('caps', caps, pass_args = TRUE)
dispatcher$add_handler(caps_handler)
```

**Note:** Take a look at the `pass_args = TRUE` in the `CommandHandler` initiation.
This is required to let the handler know that you want it to pass the list of command arguments to the callback.
All handler classes have keyword arguments like this. Some are the same among all handlers, some are specific to the handler class.
If you use a new type of handler for the first time, look it up in the docs and see if one of them is useful to you.

Not bad! However, some confused users might try to send commands to the bot that it doesn't understand, so you can use a `MessageHandler` with a `command` filter to reply to all commands that were not recognized by the previous handlers.

```r
unknown <- function(bot, update){
	bot$sendMessage(chat_id = update$message$chat_id,
                        text = "Sorry, I didn't understand that command.")
}

unknown_handler <- MessageHandler(unknown, Filters$command)
dispatcher$add_handler(unknown_handler)
```

## What to read next?

Want more? In the [next page: 'Basic Functionalities'](https://github.com/ebeneditos/telegram.ext/wiki/basic-functionalities) you can learn how to add some useful functionalities to the Bot.

## Attribution

This tutorial is adapted from [Your first bot](https://github.com/python-telegram-bot/python-telegram-bot/wiki/Extensions-–-Your-first-Bot) tutorial for `python-telegram-bot`. Functions have been named with same nomenclature so to make it easier to follow.