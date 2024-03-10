> By Davide ([SirStone](https://github.com/SirStone)) the 24th December 2023

Hello
Just the day before Christmas I want to give a present to other people who want to embark on creating an API for building bots on its own.
I've fallen in love with the original Robocode and after almost 20 years I'm still a big fan.

More than a year passed since my opening of this discussion and now, after building, re-building, and re-re-building my API in [NIM](https://nim-lang.org/), I think I got a grasp of what it's easy and
what is less easy and what walls I'm hitting.

These are programming 'stuff' I had to learn (I want to remember that my main goal was learning the NIM language from 0). Not all of these are strictly required, but eventually, one is supposed to think
about using them in a project like this:

- **WebSocket**: it's not possible to avoid these, the RTR (Robocode Tank Royale) engine is written around it. I found a good library that asynchronously handles everything and I'm pretty happy with it.
- **Async**: the async concepts are easy, but a program with more than a couple of async processes is starting to become difficult to handle right.
- **Multi threading**: It's possible to make everything work without spawning any new thread, but this is your choice, personally whit NIM I programmed the API in different ways, only with threads,
only async, with a mix of the two, and yet can't decided which one is the best for me. My main difficulty encountered with threads is the shared memory management, maybe with other languages, it's easier.
- **Overriding/overloading**: To give the possibility to a bot to receive events in the same way the original RTR does your API must have some *overridable* function.
- **Environmental variables**: if you want the bots created with your API to be booted by the original [Booter](https://github.com/robocode-dev/tank-royale/tree/main/booter)  your bot needs to read from ENVs
- **Reading from files**: the bots ingest at least 1 file from the disk, that is the JSON file that contains the "profile" of the bot.
- **JSON**: JSON is the format of all messages between the bot and the game server, you need to program the bot to handle these.
- **Game engine**: you need to be aware of the difference between, for example, `turnRight()`, `setTurnRight()`, and `setTurnRate()` to 'fill a [BotIntent](https://github.com/robocode-dev/tank-royale/blob/main/schema/schemas/bot-intent.yaml)'  with the right values.
- **Efficient handling**: the bot API engine must be as most efficient as possible, in a standard game the bot has 30ms each turn to send its intent, if not less than that, and it needs to handle
everything in a fast way so the user that creates the bot using your API have more "CPU space" to use for it's calculations.

Programming a full API is a very valid way to learn a new programming language or step up with programming after learning the basics; I've made challenging decisions and had fun watching my tests start
working bit by bit and I want to encourage others to try the same path.

In my journey of learning I found a single problem related to the Nim language probably:

I have difficulties finding an efficient way to make the `go()` called by the `run()` method due to its async/different thread nature and heap/stack limitations.
I'm able to find a way to make this work but every time I can't get rid of a certain number of skipped turns, even if everything is working in a local machine and the bot is not doing anything, and this
effect is never 0 but the magnitude is erratic.

All my tests took me to these possibilities:
1. My 12-year-old MacBook Pro lacks the technology to be able to run everything smoothly, even if the processors are not spiking at all and the overall usage is low, maybe some techniques used by Nim are
not efficient enough on this old CPU.
2. The server is behaving differently sometimes, after a long time is up and running maybe, after fiddling with the GUI, stopping, restarting, changing the frame rate, unbooting, and booting.
@flemming-n-larsen maybe can share some insides about its tests/feel on the stability in the long runs. 
3. I'm a bad programmer, at least in Nim, and still need to find the proper way to program this part.

## Suggestions on where to start
These are the steps I would follow to start from scratch again:
1. Program the way you can instantiate a new `bot` passing the JSON configuration.
2. Program the way to start a connection with an `RTR server` and try to receive the `Handshake`.
3. Try to answer the `Handshake` so the servers accept the bot
4. Now try to implement the `run()` and `go()` method. This step is the most challenging for me.
5. Implement a way to listen to messages/events coming from the server and implement its response/handling.
6. Implement the callable function that makes the bot programmable.
7. Implement the handling of turning/radar/gun/moving/firing correctly.

An easy way to test if the API is working is re-implementing the [Sample Bots](https://github.com/robocode-dev/tank-royale/tree/main/sample-bots), every bot is going to challenge your API with different
functionalities and you know how a sample bot should behave. For example in this [reply](https://github.com/robocode-dev/tank-royale/discussions/52#discussioncomment-5708402) I've pasted some successful
tests, but if you look carefully there are only a single action taken one after the others and never mixed together, good for something like `Walls` but as soon I've implemented the `VelocityBot` this was
not working at all as intended, so I had to rethink a lot of my project.

## Automated test
There is no automated test already implemented and usable for your API/Bots, depending on the language of your choice you need to bring up all tests on your own, but what is possible to do, and I've
done this, is create a test that boots up a server, boots up a Controller to send and receive the messages from the server, boot up 2 or more bots and use the Controller to command the Server to start
the game. The Controller will receive the updates or the bot itself can test its own values; all these without using the GUI. It's really up to you how to test your API/Bots.

## End
Hopefully, with these insights, I'm helping someone now or in the future to have a smoother approach. This project deserves more visibility due to the potential it brings to the plate.

Cheers and Happy Christmas to everybody!

---

> 10/03/2024 - Here the Sequence Diagram: **Interaction between actors**

#### This should describe what I think should be (or help me find out) the best way to implement the Bot Library interaction with the user code, the library and the game server process.

## Actors
- SERVER: Is the server process that handles the game, in this diagram is considered an autonomous process, its beahaviour is not under control of the user
- LIB: Is the library that handles the communication with the game server, handles the requests from the Bot, handles all scaffolding necessary to make it work 
- BOT: Is the user code that implements the Bot API
- IntentSender: Is an ausiliary thread that handles to send the Intent to the server
- BotRunner: Is an auxiliary thread that handles to run the Bot 'run()' method and keeps bot's Intent flow 'alive' until bot itself is still running if the user stopped to do that ('run()' exited)

```mermaid
sequenceDiagram
    participant SERVER
    participant LIB
    actor BOT
    participant IntentSender
    participant BotRunner

    activate SERVER
    Note over BOT: the user starts the bot <br> by activating the library
    activate BOT

    BOT->>LIB: start(json)
    deactivate BOT

    activate LIB
    Note over LIB: connection with the server
    Note over LIB: listening for events <br> from the server

    SERVER--)LIB: roundStarted-event

    Note over LIB: set RUNNING to true

    activate LIB

    LIB--)BOT: onRoundStarted(event)
    activate BOT
    deactivate BOT

    LIB--)BotRunner: create a new BotRunner
    activate BotRunner
    
    LIB--)IntentSender: create a new IntentSender
    deactivate LIB
    activate IntentSender

    Note over BotRunner: START
    Note over IntentSender: START
    IntentSender->>IntentSender: wait GO
    deactivate IntentSender

    BotRunner->>BOT: BOT custom run()
    deactivate BotRunner
    activate BOT

    loop usually doesn't return until RUNNING is true
        opt BOT can call for a go() at any time
            BOT->>IntentSender: go()
            deactivate BOT
            activate IntentSender
            IntentSender--)LIB: sendIntent()
            activate LIB
            LIB--)SERVER: Intent
            deactivate LIB
            IntentSender->>IntentSender: wait NEXT_TURN
            IntentSender->>BOT: return go()
            activate BOT
            IntentSender->>IntentSender: while is RUNNING <br> wait GO
            deactivate IntentSender
        end
    end

    BOT->>BotRunner: return BOT custom run()
    deactivate BOT
    activate BotRunner

    loop while bot is RUNNING
        BotRunner->>IntentSender: go()
        deactivate BotRunner
        activate IntentSender
        IntentSender--)LIB: sendIntent()
        activate LIB
        LIB--)SERVER: Intent
        deactivate LIB
        IntentSender->>IntentSender: wait NEXT_TURN
        IntentSender->>BotRunner: return go()
        IntentSender->>IntentSender: while is RUNNING <br> wait GO
        deactivate IntentSender
    end
    Note over BotRunner: EXIT when RUNNING is false


    SERVER--)LIB: tick-event
    Note over LIB: notify NEXT_TURN

    opt Events that can occur anytime
        SERVER--)LIB: bot-death-event <br> won-round-event <br> game-aborted-event <br> game-ended-event <br> round-ended-event
        activate LIB
        Note over SERVER,LIB: all these <br> set RUNNING to false
        LIB--)BOT: onDeath(event) <br> onRoundWon(event) <br> onGameAborted(event) <br> onGameEnded(event) <br> onRoundEnded(event)
        deactivate LIB
        activate BOT
        deactivate BOT

        SERVER--)LIB: generic-event
        activate LIB
        LIB--)BOT: onGenericMethod(generic-event)
        deactivate LIB
        activate BOT
        deactivate BOT
    end

    opt BOT can call for a go() at any time
        BOT->>IntentSender: go()
        activate IntentSender
        IntentSender--)LIB: sendIntent()
        activate LIB
        LIB--)SERVER: Intent
        deactivate LIB
        IntentSender->>IntentSender: wait NEXT_TURN
        IntentSender->>BOT: return go()
        IntentSender->>IntentSender: while is RUNNING <br> wait GO
        deactivate IntentSender
    end

    Note over LIB: @any moment<br>as the CONNECTION is false <br> set RUNNING to false <br> and the bot will EXIT
    LIB--)BOT: onDisconnectMethod(disconnect-event)
    activate BOT
    deactivate BOT

    deactivate LIB

    Note over LIB: EXIT
    Note over IntentSender: EXIT when RUNNING is false
    Note over SERVER: unknown status
   
    deactivate SERVER
```
