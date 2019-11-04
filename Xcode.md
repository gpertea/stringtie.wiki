## Working on StringTie using Xcode

StringTie was mainly developed on Linux and OS X using GCC's C++ compiler with GDB for debugging, using Eclipse as an IDE. Unfortunately lately on MacOS the gdb support/compatibility has become very poor, and working on Eclipse with gdb for debugging is practically impossible (at the time of this writing). So we have to switch to Xcode. Unfortunately Xcode doesn't fully work with Makefile projects as nicely as Eclipse does, so we have to create a new Xcode project for StringTie development, following specific steps in order to obtain a proper working environment with good code completion and interactive debugging features. These steps are shown below, and they are intended for developers who have no previous experience with Xcode (with some occasional comparisons with Eclipse).

### 1. Creating an Xcode project for StringTie


### 2. Using Xcode for StringTie development and debugging

Assuming we have now a working Xcode project which can build StringTie successfully, following the guidelines above, here there are a few tips about how to perform basic development tasks in Xcode (for first-time Xcode users).

#### Starting a debug session
Note that Xcode, as opposed to Eclipse, does not have a dedicated "start debug session" button. Instead, the same Play/Run button is being used in Xcode to run the program and to start a debugging session. That's why a **breakpoint** should be first set in order to make the program execution stop and actually enter "debug mode", or "step-by-step debugging". A breakpoint can be easily set by clicking on any of the line numbers shown on the left side ruler for the source code editing window.

#### Providing command line arguments





