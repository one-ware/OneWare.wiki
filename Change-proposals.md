# ⚠️ Breaking change: `ILogger` interface update

## Summary

The `OneWare.Essentials.Services.ILogger` interface has been replaced to `Microsoft.Extensions.Logging.ILogger`:

- **Removed Parameters:**  
  `bool showOutput` and `bool showWindow` parameters are not available anymore. Their responsibilities are now handled by the dedicated class `UserNotification`

- **Unified console theming:**  
  `ConsoleColor color` parameter has been **removed** for a unified theming.

- **Access Pattern improved:**  
  `ILogger` is globally accessible via `AppServices.Logger`. The Logger will be configured during `StudioApp.Initialize()`. The default logger (e.g. for unit tests) writes to `Console`.

### Migration Guide

#### Example 1

```cs
//before
_logger.Error(message, exception, showOutput: true, showDialog: true);

//after
AppServices.Logger.LogError(ex, message);
UserNotification.NewError(message)
  .ViaOutput() //optional parameter IBrush (default is red for errors)
  .ViaWindow() //optional parameter Window
  .Send();
```

#### Example 2

```cs
//before
_logger.Log(message, exception, showOutput: true, Brushes.Green);

//after
AppServices.Logger.LogInformation(ex, message);
UserNotification.NewInformation(message)
  .ViaOutput(Brushes.Green)
  .Send();
```

#### Example 3

```cs
//before
_logger.Warning(message, exception, showOutput: false, null, showWindow: true, currentWindow);

//after
AppServices.Logger.LogWarning(ex, message);
UserNotification.NewWarning(message)
  .ViaWindow(currentWindow)
  .Send();
```

### Why this change was made

+ ✅ Better separation of concerns
  - ILogger is now focused solely on logging
  - Notifications are handled by the dedicated UserNotification class

+ ✅ Loosely coupled UserNotification components
  - Change decouples notification sending from receiving (UI/UX)
  - improved future viability

+ ✅ Simplified consumption
  - Global availability
  - Cleaner constructors (ILogger is a cross-cutting-concern and therefore was constructor injected or accessed via IoC container in many classes)
  - Change doesn't violate the dependency inversion principle. With `AppServices.InitLogger(ILogger logger)` replacing or mocking is still possible