###Via Code


## Getting started

To get started install the *Serilog.Sinks.Splunk* package from Visual Studio's *NuGet* console:

```powershell
PM> Install-Package Serilog.Sinks.Splunk
```

Set up to log via TCP

```csharp
var log = new LoggerConfiguration()
    .WriteTo.SplunkViaTcp("127.0.0.1", 10001)
    .CreateLogger();
```

Or maybe UDP

```csharp
var log = new LoggerConfiguration()
    .WriteTo.SplunkViaUdp("127.0.0.1", 10000)
    .CreateLogger();
```

Or maybe HTTP

```csharp
var generalSplunkContext = new Context(Scheme.Https, "127.0.0.1", 8089);

var transmitterArgs = new TransmitterArgs
{
    Source = "Splunk.Sample",
    SourceType = "Splunk Sample Source"
};

const string username = "my splunk user";
const string password = "my splunk password";
const string splunkIndex = "mysplunktest";

var serilogContext = new SplunkContext(generalSplunkContext, splunkIndex, username, password, null, transmitterArgs);

var log = new LoggerConfiguration()
     .WriteTo.SplunkViaHttp(serilogContext, 10, TimeSpan.FromSeconds(5))
    .CreateLogger();
```
###Via App Settings

*TODO*