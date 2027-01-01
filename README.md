# Lab 14 – Factory Design Pattern

A simple C# console application demonstrating the Factory Design Pattern.

## Project files
- `INotification.cs`: defines the common notification interface.
- `EmailNotification.cs`: sends an email notification.
- `SMSNotification.cs`: sends an SMS notification.
- `NotificationFactory.cs`: creates a notification object based on the supplied type.
- `Program.cs`: demonstrates email and SMS notifications.

## Run
Install the .NET 8 SDK, then run:

```bash
dotnet run --project FactoryDP.csproj
```

## Expected output
```text
Email sent: Hello via email!
SMS sent: Hello via SMS!
```
