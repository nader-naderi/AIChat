# AIChat — chat application adaptation / prototype

An experimental adaptation of the BlazingChat application. The historical repository roadmap proposes adapting chat towards an AI assistant; the reviewed source does not establish a working generative-AI integration.

## Attribution and scope
The commit history explicitly merges [Abhayprince/BlazingChat](https://github.com/Abhayprince/BlazingChat). This is derived work, not a wholly original chat architecture. The later repository commit records moving storage from SQL Server to SQLite and refreshing the migration.

## Source map
- [BlazingChat/Server](BlazingChat/Server): ASP.NET Core .NET 6 server, host composition, EF Core SQLite setup and message entities.
- [BlazingChat/Client](BlazingChat/Client): client referenced by server project.
- [BlazingChat/Shared](BlazingChat/Shared): shared project.
- [Server project](BlazingChat/Server/BlazingChat.Server.csproj): ASP.NET Core WebAssembly hosting and authentication packages.

## Reproduce / inspect
Use a local isolated .NET 6 environment, fresh configuration and a disposable SQLite database. Inspect upstream licensing and preserve its notices. No current build, security review, AI integration, or deployment was verified.

## Original project roadmap

# AIChat - AI Assist for your daily working routine

> Chat with AI
---------------------------------------

Todos:

- Disable Chat with other users
- Enable Only Chat with the AI
- Send message on enter
- Phone number auth
- delete message
- edit message
- chat background
- Enhance Profile Picture
- Add Search bar
- Drop down Menu
- Change Theme
- Implement Basic Generitive AI

-------------------------------

