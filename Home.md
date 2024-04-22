# The Serilog Splunk Sink 

This sink provides a number of ways to log to Splunk via Serilog.  Wrapping the new [Splunk SDK](http://dev.splunk.com/view/csharp-sdk-pcl/) and [Common Logging](https://www.nuget.org/packages/Splunk.Logging.Common/) the sink provides a simple way to get up and running with Splunk in .Net apps.

To help you get started check out the following links:

 - [Configuring Serilog to log to Splunk](https://github.com/serilog/serilog-sinks-splunk/wiki/Configuring-the-sink)
 - [Setting up Splunk](https://github.com/serilog/serilog-sinks-splunk/wiki/Setting-up-Splunk)

A list of issues can be found or added to over at [the Issue List](https://github.com/serilog/serilog-sinks-splunk/issues)

## 4.0.0+ Breaking Changes

### Event Collector Path

Version 3.7.0 used URI path of `services/collector`. 4+ uses `services/collector/event`, you may need to alter this in your configuration.

### Windows TLS 1.2

Occasionally, Windows servers running .Net Framework applications may continue to use TLS 1.0 to attempt connections to Splunk. If you experience this issue, you can force all .Net Framework applications to use TLS 1.2 with the following registry entry:

```cmd
reg add HKLM\SOFTWARE\Microsoft\.NETFramework\v4.0.30319 /v SchUseStrongCrypto /t REG_DWORD /d 1
```