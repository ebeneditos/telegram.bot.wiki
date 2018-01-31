In this page you will learn how the Telegram Bot API works and how you can connect it from R using the `telegram.ext` package, with the following sections:

- [Creating a Telegram Bot](#creating-a-telegram-bot)
- [Introduction to the Telegram Bot API](#introduction-to-the-telegram-bot-api)
- [The `telegram.ext` Package](#the-telegramext-package)

So, let's *get started!*

### Creating a Telegram Bot

To begin, though, you'll need to create a Telegram Bot in order to get an Access Token. You can do so by talking to [@BotFather](https://telegram.me/botfather) and following a few simple steps (described [here](https://core.telegram.org/bots#6-botfather)).

After doing so, BotFather will send you a "Congratulations" message, which will include a token. The token should look something like this:

`123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`

For the rest of this tutorial, we'll indicate where you need to put your token by using `<your-bot-token>` or just `TOKEN`. Take note of the token, as we'll need it in the code that we're about to write.

### Introduction to the Telegram Bot API

You can control our Bot by sending HTTPS requests to Telegram. This means that the simplest way to interact with our Bot is through a web browser. By visiting different URLs, you send different commands to your Bot. The simplest command is one where you get information about your Bot. Visit the following URL in your browser (substituting the `TOKEN` that you got before):

`https://api.telegram.org/bot<your-bot-token>/getMe`

The first part of the URL indicates that you want to communicate with the Telegram API (`api.telegram.org`). You follow this with `/bot` to say that we want to send a command to your Bot, and immediately after you add your `TOKEN` to identify which bot you want to send the command to and to prove that we own it. Finally, you specify the command that you want to send (`/getMe`) which in this case just returns basic information about our Bot using JSON.

#### Retrieving messages sent to our Bot

The simplest way to retrieve messages sent to your Bot is through the `getUpdates` call. If you visit `https://api.telegram.org/bot<your-bot-token>/getUpdates`, you'll get a JSON response of all the new messages sent to your Bot. Try sending a message to your Bot and visit that URL.

#### Sending a message from our Bot

The final API call that we'll try out in our browser is that used to send a message. To do this, you need the chat ID for the chat where we want to send the message. There are a bunch of different IDs in the JSON response from the `getUpdates` call, so make sure you get the right one. It's the id field which is inside the chat field. Once you have this ID, visit the following URL in your browser, substituting `<chat-id>` for your chat ID.

`https://api.telegram.org/bot<your-bot-token>/sendMessage?chat_id=<chat-id>&text=TestReply`

Once you've visited this URL, you should see a message from your Bot sent to your which says "TestReply".

### The `telegram.ext` Package

You could program with R some functions that sends these HTTPS request and processes its response. Fortunately, there is a package that allows you to do that: `telegram.ext`, which uses `httr` and `jsonlite` packages to do such work. Additionally, it features a number of tools to make the development of Telegram bots with R easy and straightforward, providing an easy-to-use interface that takes some work off the programmer.

Thus, the `telegram.ext` package consists of several `R6` classes, and the API is exposed via the `Bot` class. The methods are the snake_case equivalents of the methods described in the official [Telegram Bot API](https://core.telegram.org/bots/api). The exact camelCase method names as in the Telegram docs are also available for your convenience. So for example `Bot$get_updates` is the same as `Bot$getUpdates`.

#### Creating a Bot instance

To get a feeling for the API and how to use it with `telegram.ext`, we will reproduce the URL based example we just saw, done with R with this package.

First, create an instance of the `Bot`, where `TOKEN` should be replaced by the API token you received from `@BotFather`:

```r
# install.packages("devtools")
devtools::install_github("ebeneditos/telegram.ext")

bot = Bot(token = 'TOKEN')
```

To check if your credentials are correct, call the [getMe](https://core.telegram.org/bots/api#getme) API method:

```r
print(bot$get_me())
```

**Note:** Bots can't initiate conversations with users. A user must either add them to a group or send them a message first. People can use ``telegram.me/<bot_username>`` links or username search to find your bot.

#### Getting and retreiving messages

You can get updates from your bot with the command:

```r
updates <- bot$get_updates()
```

This will retreive a `list` generated from the JSON response from the server. In order to send a response, you can do it so with the following command:

```r
bot$send_message(chat_id = <chat-id>, text = 'TextReply')
```

### What to read next?

If you want to learn how to build a bot that is continuously running and is able to respond to multiple input data formats, you can check the next section, [Your first R Bot in 3 steps](https://github.com/ebeneditos/telegram.ext/wiki/Tutorial-–-Your-first-R-Bot-in-3-steps).

### Attribution

This page was inspired by [this tutorial](https://www.codementor.io/garethdwyer/building-a-telegram-bot-using-python-part-1-goi5fncay).