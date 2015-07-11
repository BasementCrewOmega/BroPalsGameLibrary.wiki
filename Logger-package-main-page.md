This page describes the Logger package and how to use its members.

The logger package only contains 2 very simple classes which are only there to provide a level of indirection to error reporting and information reporting. There are two classes:

1. ErrorLogger
2. InfoLogger

But they each function in the exact same way.

If an error occurs, report it using:

    ErrorLogger.println("Error");

If you want to print something for debugging or to let yourself know you're code works, use

    InfoLogger.println("It worked!");

Both InfoLogger and ErrorLogger have the same methods as each other. The only difference is that InfoLogger's default print location is `System.out` while ErrorLogger's default print location is `System.err`.

If you want to put that output to a text file, then you can use

    InfoLogger.openInfoLog(new File("output.txt"));

for InfoLogger, or

    ErrorLogger.openErrorLog(new File("error.txt"));

for ErrorLogger.

### Silencing the loggers

If you want to quickly stop printing everything from InfoLogger or ErrorLogger, you can call `setSilient()` to either enable or disable printing.

    InfoLogger.setSilent(false); // stop InfoLogger from printing
    ErrorLogger.setSilent(false); // stop ErrorLogger from printing