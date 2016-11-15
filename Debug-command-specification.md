The **debug** command is specified after **run** command.


tns debug <platform> [--device <Device ID> | --emulator] [--attach | --detach] [--appID <app id>] --debug-brk

Examples:

tns debug android

//starts the project in the current folder with V8 debuggger enabled

tns debug android --appID com.example.MyApp

// starts the app with ID com.example.MyApp with V8 debuggger enabled

tns debug android --appID com.example.MyApp --debug-brk

// starts the app with ID com.example.MyApp with V8 debuggger enabled and waiting until debug client tools are connected

