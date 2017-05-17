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
` Agent.start_link(fn -> %Coordinate{} end)`
#### start_link/4
