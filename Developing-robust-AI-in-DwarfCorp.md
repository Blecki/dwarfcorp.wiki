
* This is currently being written ... may not make sense right now...*
# Developing Robust AI in *DwarfCorp*

[DwarfCorp](www.dwarfcorp.com) is an [open-source (MIT licensed)](https://github.com/CompletelyFairGames/dwarfcorp) base building strategy game from Completely Fair Games, slated for release in September 2017. While the game is in development, we provide [free builds on our website](www.dwarfcorp.com/site/download). The game is inspired by [Dwarf Fortress](http://www.bay12games.com/dwarves/) by Bay 12 Games, and of course [Minecraft](http://minecraft.net), among other similar games in the same genre.

In *DwarfCorp*, the player manages a colony of capitalist Dwarves who mine, collect resources, build and fight in a 3D procedurally voxel world. The Dwarves are controlled through a simple RTS-style control scheme where the player selects employees and assigns them tasks. 

In a game like this, the units under the player's control have to be largely autonomous. That is, they should make their own decisions and respond to changes in the world in real-time.

Since *DwarfCorp* has such a complicated world (3D destroyable terrain, water, lava and other hazards, enemy creatures that can harass the Dwarves, etc.) this is not an easy task. After we started working on the game in late 2012, we've gone through several re-designs of the AI system. In this article, I'd like to give an overview of what worked and what didn't. And, since the game is open-source, you can read along in our source code to get an idea of what I'm talking about. Warning: this is a technical article full of jargon and code.

## Task Executation vs. Management

The first thing that we have to make clear is what we mean by *AI*. The AI system in *DwarfCorp* is divided into two parts: the task management system, and the task execution system. Roughly speaking, the task management system assigns tasks among many Dwarves, while the task execution system figures out how to get one dwarf to complete one task.

### Task Execution
The task execution system answers the question *"How do I accomplish my goal?"*. Given some task (for example, gathering an item or mining a block) we want to know the sequence of actions that the Dwarf should take to accomplish that goal, and we want to control exactly how those actions are carried out. We also want to do this in a *robust* way. The Dwarf might get interrupted during the execution of the task. The terrain might change. Things might disappear. The Dwarf might get set on fire. I don't know, and neither does the Dwarf ahead of time -- but he/she needs to figure out how to respond should any of those things happen.

Your first thought might be "Okay, I will just write a script that tells the Dwarf how to accomplish its task". That's fine, but also very labor intensive and complicated, especially if you think about all the things that could go wrong while the dwarf is following the script. 

You might also wonder what the best way to script the AI system within a game loop. Should the script be in a thread? Should it work on a tick-by-tick basis? Should it be state-based? Should it be asynchronous? Event-driven? How much should be generated on the fly, versus pre-scripted by hand? Eventually you will settle on one of the basic patterns of AI development. All of the patterns work -- but all  of them have certain flaws that you should know about before using them.

All of these questions plagued *DwarfCop* early in development, and we explored a lot of alternatives before settling on something that worked for us.

#### First Attempt: State Machines
If you've spent any time AI programming, you've probably come accross [Finite State Machines (FSMs)](https://en.wikipedia.org/wiki/Finite-state_machine), and its no wonder. They're a very old concept, and are extremely simple and general. That can make them fairly expressive and powerful. Their greatest strengths are unfortunately also their greatest weaknesses. In my experience they are *absolutely terrible* for making and maintaining complex AI systems because of their generality and simplicity.

With an FSM, you've got certain "States" that the agent can be "In", and a series of "Transitions" between these "States" based on certain conditions. Within each "State", the agent performs a certain action until it can transition out of the state to another one. To design the AI, you define a bunch of states, and hook them up using a *transition table*. This is a frankly tedious process that takes a lot of skill to get right.


### Task Management
The Task Management system answers the question: *"What should I be doing right now?"*, it takes a list of tasks, a list of agents, and then assigns the tasks to the agents. Throughout development, the Task Management system has not changed much. We have a `Task` class that represents a goal for a Dwarf to achieve, with a cost and priority.

```csharp
// Represents a goal for a Dwarf to carry out, such as collecting an item or 
// mining.
class Task
{
    // Dwarves prefer to do tasks with higher priority over tasks with lower
    // priority. Dwarves will drop their current task 
    // to carry out one with higher priority.
    enum Priority
    {
        Eventually,
        Low,
        Normal,
        High,
        Urgent
    }
    
    public Priority TaskPriority {get; set;}
    
    // Get the cost of carrying out this task for the given agent. Dwarves
    // perform tasks from least to most costly within priority order.
    public virtual float GetCost(AI agent)
    {
       //...
    }
    
    // Some agents simply cannot carry out a given task.
    public virtual bool IsPossible(AI agent)
    {
       // ..
    }

    // If the task has failed, we need to know whether it is worth it to retry
    // the task.
    public virtual bool ShouldRetry(AI agent)
    {
    
    }
}
```
To make new tasks, we simply extend `Task` and fill out the necessary virtual function calls. Some example tasks include `DestroyBlock`, `GatherItem`, `KillEntity`, `GuardPlace`, `LookInteresting` and `HealThyself`. The cost of the task is usually a heuristic like te distance of the dwarf to the item that they're supposed to interact with, or the number of items in the Dwarf's backpack.

Once we have a list of tasks, we can assign them to Dwarves in a way which minimizes the total cost. An optimal way of doing this is the [Hungarian Algorithm](https://en.wikipedia.org/wiki/Hungarian_algorithm). We use this when the number of tasks is small, but unfortunately since the algorithm runs in `O(N^3)` time, we have to resort to a simple greedy algorithm when the number of tasks/dwarves increases beyond something like 10. The greedy algorithm simply assigns the highest priority Task to the Dwarf with the lowest cost. This has the unfortunate side effect that one Dwarf might get assigned all the tasks just because he/she is the cloest. To mitigate this effect, we multiply the cost of a Task by the number of tasks a Dwarf has already been assigned.

Dwarves individually have a `Task Queue` which takes the form of a priority queue that is sorted into bins from highest to lowest priority followed by highest to lowest cost. It ends up looking something like this:

| Task  | Priority  | Cost  |
|---|---|---|
| Kill Goblin 92   | Urgent   | 1.5  |
| Kill Elf 105  | Urgent | 1.0  |
| Heal Thyself  | High  | 3.4   |
| Mine block 382 | Normal | 1.0 |
| Mine block 118 | Normal | 1.8 |
| Gather wood | Normal | 2.4 |
| Talk with friend | Low | 0.4 |
| Make crafts | Low | 4.8 |
| Look interesting | Eventually | 0.0|

`Current Task: Kill Goblin 92`

The dwarf prefers to do the things of highest priority first (like eliminating nearby threats), followed by things of lesser priority (like doing tasks that the player directly told them to do), and finally tasks that were generated by the Dwarf just to make things interesting (like playing animations or leisure tasks).

Whenever a task of higher priority than the currently active task gets pushed onto the queue, the Dwarf cancels the current task, puts it back onto the queue, and executes the higher priority task first. This allows the Dwarf to continue on with his/her day even when something interrupts what they're doing (which is critical for having robust AI). We implemented this system soon after combat was introduced to the game, because Dwarves would get confused about whether they were supposed to be following the player's orders or responding to critical threats from enemies.

## The dreaded Task Loop

Another important thing to note is that Dwarves should *always be doing something*, even if they haven't been explicitly assigned something to do -- even if the *someting* they're doing is just playing an idle animation or wandering around the rooms of the colony. Otherwise they look too robotic and sta

One of the ways this problem can manifest itself is in what we like to call the dreaded *Task Loop*. If the Dwarf has only one task (like mining a block), and that task repeatedly fails for whatever reason (say for example the block is unreachable, or the dwarf keeps getting interrupted by damage), we don't want the dwarf to just be sitting there trying again and again. So each time a task fails, we increase its cost a little, and eventually knock it down a peg in priority until the Dwarf prefers not to do it anymore.