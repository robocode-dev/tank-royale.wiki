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
> 16/06/2024 - removed the Sequence Diagram due wrong logic and difficulties to understand it, added a state diagram to show what now I think is the correct logic; It's easier to understand and does not give too much details in how to implement it.

```mermaid
stateDiagram-v2
    state check_connection <<choice>>
        [*] --> CONNECT
        CONNECT --> check_connection: connection success?
        check_connection --> [*]: no
        state running_fork <<fork>>
        state running_join <<join>>
        check_connection --> running_fork: yes
            running_fork --> MAIN
            state MAIN {
                state IO_fork <<fork>>
                state IO_join <<join>>
                    [*] --> IO_fork
                    IO_fork --> LISTEN_MESSAGES
                    LISTEN_MESSAGES --> ADD_TO_IN_QUEUE: message received
                    ADD_TO_IN_QUEUE --> LISTEN_MESSAGES
                    IO_fork --> CHECK_OUT_QUEUE
                    CHECK_OUT_QUEUE --> SEND_MESSAGE: message
                    SEND_MESSAGE --> CHECK_OUT_QUEUE
                    CHECK_OUT_QUEUE --> IO_join: CONNECTION = false
                    LISTEN_MESSAGES --> IO_join: CONNECTION = false
                    IO_join --> [*]
            }

            running_fork --> BOT
            state BOT {
                CODE(run) --> GO(run)
                [*] --> CODE(run)
                GO(run) --> WAIT_NEXT_TURN(run): intent to out_queue
                WAIT_NEXT_TURN(run) --> CODE(run)
                CODE(run) --> automatic_GO(automatic_go)
                automatic_GO(automatic_go) --> WAIT_NEXT_TURN(automatic_go): intent to out_queue
                WAIT_NEXT_TURN(automatic_go) --> automatic_GO(automatic_go): next turn
                automatic_GO(automatic_go) --> [*]: RUNNING = false
            }
            
            running_fork --> EVENT_HANDLER
            state EVENT_HANDLER {
                [*] --> CHECK_IN_QUEUE
                CHECK_IN_QUEUE --> HANDLE_QUEUE: queue not empty
                HANDLE_QUEUE --> CHECK_IN_QUEUE: queue handled
                HANDLE_QUEUE --> HANDLE_EVENT: event
                HANDLE_EVENT --> HANDLE_QUEUE
                HANDLE_EVENT --> CALL_BOT_METHOD
                CALL_BOT_METHOD --> HANDLE_EVENT
                CALL_BOT_METHOD --> GO()
                GO() --> WAIT_NEXT_TURN: intent to out_queue
                WAIT_NEXT_TURN --> CALL_BOT_METHOD: next turn
                CHECK_IN_QUEUE --> [*]: RUNNING = false
            }
            
            running_join --> [*]
            MAIN --> running_join
            BOT --> running_join
            EVENT_HANDLER --> running_join

```