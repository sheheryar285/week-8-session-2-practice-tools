# Practice: tools

All results are from `gemini-3.5-flash-lite`.

## 1. Add a tool

`roll_dice` is in [server/agent/tools/dice.py](server/agent/tools/dice.py). I asked "Roll a 20-sided die."

```
[requires_action, 193 in, 0 thinking, 16 out]
  tool roll_dice({'sides': 20}) -> 9
[completed, 222 in, 0 thinking, 16 out]
```

The reply was "I rolled a 20-sided die and it landed on 9."

`sides` must be at least 1. If the model sends 0, Pydantic refuses it before the function runs, and the model gets a message saying why.

## 2. Break the description

I changed the description of `get_date_time` to "Does a thing" and asked "What time is it?" three times.

**Does the model still use it?** Yes, all three times. The name `get_date_time` says enough on its own. With a vague name as well, the model would have nothing to go on.

The description is back to "Get the current date and time".

## 3. Two at once

I asked "What time is it, and roll a 6-sided die."

```
[requires_action, 198 in, 0 thinking, 26 out]
  tool get_date_time({}) -> Monday, 2026-12-21T20:56:15+05:00
  tool roll_dice({'sides': 6}) -> 1
[completed, 281 in, 0 thinking, 40 out]
```

**Two tool calls, and two calls to the model.** The model asked for both tools in one reply, and both results went back together. The `call_id` tells the model which result belongs to which request.

## 4. Hit the limit

I asked "Roll a 6-sided die, then roll a die with that many sides."

```
[requires_action, 201 in, 0 thinking, 15 out]
  tool roll_dice({'sides': 6}) -> 2
[requires_action, 229 in, 0 thinking, 14 out]
```

The reply was "I needed more than one round of tools to answer that." The model can't ask for the second roll until it knows the first, so it needs two rounds. The second `requires_action` is that request, and our code stops there.

## 5. Explain it

> If we give the agent a tool to delete records, can it delete our whole database?

Only if we build a tool that allows it: the agent can't delete anything itself, it can only ask, and our code decides what actually runs. We can limit the tool to one record at a time, check every request, and have a person approve it first.
