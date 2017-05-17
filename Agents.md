# Agents
> Secret Agent, Man

## Why Agents?

Data structures like maps or structs have short shelf lives. They will delteded by the garbage collector as soon as they pass out of scope and are dead as a door nail. In order to have access to that data structure, we need some way of accessing it's data in other processes. Furthermore, sounds like data structures are only available in a single process. This makes sense, as processes cannot share state with other processes. That would defeat the point of functional programming. To solve those two problems, enter agents.

## What Agents?

1. They are long-lived processes which hold state
2. Respond to requests from other processes

Cool, but what is it made of? They are abstraction of `GenServer` which is something with OTP. Seeing the jobs they perform, they are effectively lightweight servers that in the VM.

## How Agents

Before you create an agent, you need to determine if you'd like to link them to another process or not. (Linking to a process means if the parent process crashes, it's child processes will also crash. Neat-o :100:)

### Linking Agents
#### start_link/2
This takes an anonymous function to set the state and an optional list of options.
` Agent.start_link(fn -> %Coordinate{} end)`

This sucker could return three different return values depending on how it was ran.

1. `{:ok, pid} ` - success
2. `{:error, :already_started, pid} - when the agent PID already exists
3. `{:error, reason}` - Cannot be started for reasons

Pattern matching FTW

```elixir
iex> {:ok, coord} = Agent.start_link(fn -> %Coordinate{} end)
```

This will create a new variable `coord` ONLY IF the agent was successful. :100:

#### start_link/4

### Read/Update Agent's State
#### `Agent.get/3` `Agent.update/3`
- the agent PID
- an anonymous function to manipulate the state
- an optional timeout value which defaults to 5000 ms.
#### `Agent.get/5`
- Agent PID
- Module name
- function name
- arguments
- optional timeout value which defaults to 5000 ms.