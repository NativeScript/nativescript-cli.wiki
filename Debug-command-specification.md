The **debug** command is specified after **run** command.


tns debug <platform> [--device <Device ID> | --emulator] [--attach | --detach] [--debuggerPort <port>] [--appID <app id>] --debug-brk

Examples:
tns debug android
```
>>starts the project in the current folder with V8 debuggger enabled
```
tns debug android --appID com.example.MyApp

// starts the app with ID com.example.MyApp with V8 debuggger enabled


tns debug android --debuggerPort 12345

// starts the project in the current folder with V8 debuggger enabled and debugger port set to 12345

tns debug android --appID com.example.MyApp --debug-brk

// starts the app with ID com.example.MyApp with V8 debuggger enabled and waiting until debug client tools are connected

