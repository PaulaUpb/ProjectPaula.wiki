PAULa relies on a couple of key technologies:
- .NET Core 1.1 + C# for the backend
- HTML/CSS/JS with Bootstrap and angular-js for the frontend
- SignalR for server-client communication (basically _remote procedure calls_)
- Docker for deployment

The most important class to maintain is the [PaulParser](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/Model/PaulParser/PaulParser.cs). It is responsible for browsing through PAUL's search results to retrieve all publicly available courses and updating the database.

A database update is triggered every night or on demand by sending a GET request to /Paul/UpdateAllCourses. Logs for this process can be found at /Paul/GetLogs, as can be seen in [PaulController](https://github.com/PaulaUpb/ProjectPaula/blob/master/ProjectPaula/src/ProjectPaula/Controllers/PaulController.cs). In production, these are password protected by an nginx proxy.

The same file is also responsible for providing a [lightweight API](https://gist.github.com/cbruegg/ffc1d42ce74481bbd49dc9aa23b7018a) that is used by a couple of services.