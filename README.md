# WsApp

A simple WebSocket echo server built with ASP.NET Core 8 running on Linux.

## Requirements

- .NET 8 SDK
- wscat (for testing)

## Run

```bash
dotnet run
```

Server runs on `http://localhost:5051`

## Test

Install wscat:

```bash
npm install -g wscat
```

Connect to the WebSocket:

```bash
wscat -c ws://localhost:5051/ws
```

Type any message and the server will echo it back:

```
Connected (press CTRL+C to quit)
> hello
< Echo: hello
> testing
< Echo: testing
```
