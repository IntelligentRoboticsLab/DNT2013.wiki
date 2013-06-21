# Using XABSL
To describe robot behavior in a concise manner, the Extensible Agent Behavior Specification Language is used (see [this page](http://www.xabsl.de/) for more information). Before you read any further, it is important to know that XABSL divides behavior into four separate concepts:

1. Agents, which contains behavior models called options.
2. Options are finite state machines which specify these behavior models.
3. States of an option define the actions that are active, i.e. being executed.
4. Decision trees handle state transitions. 

In the behavior editor, Options are indicated by squares, States by circles.

Any option can ask to be called with arguments by indicating field variables with a '@'. For example:

    option perform_omnidirectional_kick
    {
        /** Distance to the ball */
        float @distance [mm];
     }

This option can be called from any other option as

    perform_omnidirectional_kick(distance = 190)

## The process
XABSL code is called iteratively. As it is a finite state machine, there are no while/for loops, just states and transitions.

The behavior receives in- and output through _symbols_. Each symbol declares variables (float, bool or enum) that correspond to variables or function calls in cpp files. By specifying whether these variables are input or output, XABSL will know whether to get the value of these variables beforehand, or if it has to send the value of these variables to a corresponding variable on cpp side. Note that in the XABSL-files input variables must **never** be set, and output variables may **never** be used in logic statements.

On the cpp side, the input and output variables are fed to XABSL on every iteration. Any variables that are used in XABSL must be registered on this side.

So, the process can be described like this:
    
    iteration  |   CPP                    XABSL
       t       |            -- input -->   
               |                          decisionmaking   
               |            <-- output --
               |  framework
       t+1     |            -- input --> 

# XABSL and Berlin United
The main agent is _spl\_play\_soccer_. This agent calls the option _initial\_ready\_set\_play_, from where the lower-level behaviors are called. After initial calibration, the option _spl\_decide\_role specifies which robot should execute which behavior. It is in this option that the strategy can be altered without breaking the gamestate transitions.

## Adding options (behavior)
To add custom options, follow these steps:
   
  1. Create a new .xabsl file (choose a fitting name for your option!) and save it in the correct folder - for example, goalie-related stuff goes in folder `Options/Soccer/Goalie`.
  2. Make sure it is included in the agents.xabsl file.
  3. Call your option from higher-level options, as if it were a function ( `<name>();` ). 
  4. Compile the behavior! Note that reloading the agents.xabsl file may be necessary for changes to take effect.

### Compilation
From https://github.com/BerlinUnited/NaoTHDoc/wiki/How-to-compile-XABSL-Behavior :

  1. Set default compilation path (obligatory) -
    in XabslEditor click `Edit->Options`
    set the `Default comipation path` to following path: 
`
<naoth project path>/NaoTHSoccer/Config
`

  2. Compile behavior - 
    in XabslEditor click `open file`
    navigate to following subdirectory in your project directory:
`
NaoTHSoccer/Source/Core/Cognition/Modules/BehaviorControl/XABSLBehaviorControl
`
    select agents.xabsl and open it
    click `Compile Behavior`

The compiler creates a file with the name behavior-ic.dat and copy it to the directory `NaoTHSoccer/Config`.

**Note:** for the compilation process it doesn't matter which \*.xabsl files of the behavior is opened.

**Note2:** If the default path is not set, you may risk overwriting existing \*.xabsl files.