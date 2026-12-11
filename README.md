# Wallet face login, Windows .NET version

Signs a user into a mobile wallet with a live face check. This is the Windows .NET version, written in C#.

Used for login and small payments. Big transfers ask for a second check.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

Keep the engine files next to the built executable, or the service can't find them.

Fixes and questions are welcome. Open an issue if something breaks.
