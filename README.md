# atm deposit check for Windows .NET

Adds a face check to a large cash deposit at an ATM. This repo is the Windows .NET version (C#).

The machine captures a face and matches it to the card holder before accepting the deposit.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Running it

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

## Full pipeline

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

This is example code, not production. Tune the thresholds before shipping.
