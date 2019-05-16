# How to debug

The test adapter implementation consists of some components that run in-process and out-of-process.

To debug the `ITestExecutor` and `ITestDiscoverer` implementations, you'll need to attach to the testhost.x86.exe process.

You can either add a message box to the constructor of these classes, or use the [child process debugging power tool](https://marketplace.visualstudio.com/items?itemName=vsdbgplat.MicrosoftChildProcessDebuggingPowerTool) to setup automatic attach when the process starts.