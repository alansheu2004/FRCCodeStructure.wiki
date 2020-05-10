Everything that the robot is done through actions. There are many types of actions that derive from the `Action` abstract class (which you shouldn't directly extend). Each subsystem can run one action at a time with blocked actions queued. Subsystems can also have continuous actions that loop whenever there is no action running.

## Action States
Every action is in one of four states in the `ActionState` enum:
|State    |Meaning                                                                    |
|---------|---------------------------------------------------------------------------|
|IDLE     |The action has not started                                                 |
|BLOCKED  |The action can't be run because the subsystem is still executing an action |
|RUNNING  |The action is in progress                                                  |
|DONE     |The action has been completed                                              |

## Action Types

### Single Actions
These are single actions that affect a single subsystem, extending from `SingleAction`. 
* Constructors should call the super constructor with the subsystem as the parameter.
* `init()` is called when the action is run.
* `loop()` is called every cycle.
* Call `setDone()` to mark the action complete (put in `init()` for an instantaneous action).

### Continuous Actions
These are constant looping actions that affect a single subsystem, extending from `ContinuousAction`. 
* Similar to a `SingleAction` but only has `loop()`

### Parallel Action Groups
These are groups of actions meant to be run concurrently, finishing when all actions are completed. They instantiate from `ParallelActionGroup`
* To construct, use `new ParallelActionGroup(Action... actions)`.
* Can contain any type of action, including Sequential Action Groups.

### Sequential Action Groups
These are groups of actions meant to be run sequentially. They instantiate from `SequentialActionGroup`
* To construct, use `new SequentialActionGroup(Action... actions)`.
* Can contain any type of action, including Parallel Action Groups.

## Examples

### Wait Action
This action could be used for any subsystem.
``` java
public class Wait extends SingleAction {
    private long startTime;
    private long waitTime;

    public Wait(Subsystem subsystem, double waitTime) { //Wait time in seconds
        super(subsystem);
        this.waitTime = (long) (waitTime * 1000);
    }

    public void init() {
        startTime = System.currentTimeMillis();
    }

    public void loop() {
        if (System.currentTimeMillis() - startTime >= waitTime) {
            setDone();
        }
    }
}
```