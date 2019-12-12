PAULa relies on a couple of key technologies:
- .NET Core 1.1 + C# for the backend
- Entity Framework + SQLite for data persistence
- HTML/CSS/JS with Bootstrap and angular-js for the frontend
- SignalR for server-client communication (basically _remote procedure calls_)
- Docker for deployment

The most important class to maintain is the [PaulParser](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/Model/PaulParser/PaulParser.cs). It is responsible for browsing through PAUL's search results to retrieve all publicly available courses and updating the database. The database tables can be found in the [DatabaseContext](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/DAL/DatabaseContext.cs#L73).

A database update is triggered [every night](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/DAL/PaulRepository.cs#L80) or on demand by sending a GET request to `/Paul/UpdateAllCourses`. Logs for this process can be found at `/Paul/GetLogs`, as can be seen in [PaulController](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/Controllers/PaulController.cs). In production, these are password protected by an nginx proxy.

The same file is also responsible for providing a [lightweight API](https://gist.github.com/cbruegg/ffc1d42ce74481bbd49dc9aa23b7018a) that is used by a couple of services.

On the client-side, the most important JavaScript code resides in [timetableController.js](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/wwwroot/js/timetableController.js). Together with its C#-counterpart [TimetableHub](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/Hubs/TimetableHub.cs), it implements the server-client-communication including automatic object synchronization.

HTML files (with mixed-in C# code) can be found in the [Views](https://github.com/PaulaUpb/ProjectPaula/tree/master/ProjectPaula/src/ProjectPaula/Views) directory. The main layout is stored in the shared [_Layout.cshtml](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/Views/Shared/_Layout.cshtml) file.

Anything mentioning a _chat_ can be safely ignored. No such feature has actually been implemented.

## Entrypoints
The [Dockerfile](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/Dockerfile) sets up the environment and exposes an HTTP server on port 50000. It launches [Program.Main](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/Program.cs) which in turn sets up the HTTP server that then uses [Startup](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/Startup.cs) for a second configuration phase.

## IDEs

You can use Visual Studio or JetBrains Rider (free for students) for development. Visual Studio Code may also work.