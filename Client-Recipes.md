# Client recipes

> Lint state: restored 2026-12-09 from the pre-restructure Getting-Started page; checked against `repo@ee5f78f` (master).

Any client is a WebSocket connection speaking JSON. It sends objects with a `cmd` field, and the server replies with objects that carry a `type` field. [[Protocol]] is the full command and message reference. These recipes are the shortest working starting points.

## Connect from Python

`websockets` ships in `requirements.txt`. The server speaks protocol version 2, so a login may also carry `"protocol_version": 2`.

```python
import asyncio, json, websockets

async def main():
    async with websockets.connect("ws://localhost:8765") as ws:
        await ws.send(json.dumps({"cmd": "login", "name": "YourName"}))
        print(await ws.recv())  # starting-purse message (first login only)
        print(await ws.recv())  # welcome
        print(await ws.recv())  # initial room snapshot
        print(await ws.recv())  # stats frame (login sends welcome, room, stats)
        await ws.send(json.dumps({"cmd": "look"}))
        print(await ws.recv())  # room snapshot
        # from here, send any command and print each reply:
        # await ws.send(json.dumps({"cmd": "attack", "target": "rat"}))

asyncio.run(main())
```

## Connect from a browser console

No install is needed:

```js
const ws = new WebSocket("ws://localhost:8765");
ws.onmessage = e => console.log(JSON.parse(e.data));
ws.onopen = () => ws.send(JSON.stringify({cmd: "login", name: "YourName"}));
// then: ws.send(JSON.stringify({cmd: "look"}))
```

## Write your own client

Commands are JSON objects with a string `cmd` field, not free text. Send `{"cmd": "look"}`, `{"cmd": "move", "dir": "north"}`, `{"cmd": "attack", "target": "rat"}`, `{"cmd": "take", "item": "sword"}` or `{"cmd": "equip", "item": "sword"}`, either from a script or typed into your own client while learning. A bare `north` or `attack rat` is rejected.

### 1. Connect and log in

```python
import asyncio, json, websockets

async def main():
    async with websockets.connect("ws://localhost:8765") as ws:
        await ws.send(json.dumps({"cmd": "login", "name": "MyBot"}))
        # optional message frames (first-time purse, banked items) and the
        # welcome event precede the initial room snapshot; read until room
        while True:
            event = json.loads(await ws.recv())
            print(event)
            if event.get("type") == "room":
                break
```

### 2. Send commands and read responses

Every command is a JSON object with a `cmd` field, and the server always replies with a JSON object that has a `type` field. The central type is `room`, the full state of your current room (exits, NPCs, items, other players). The server pushes it after every move, look and login, and whenever the room changes.

```python
async def act(ws):
    await ws.send(json.dumps({"cmd": "look"}))
    event = json.loads(await ws.recv())

    await ws.send(json.dumps({"cmd": "move", "dir": "north"}))
    event = json.loads(await ws.recv())

    await ws.send(json.dumps({"cmd": "attack", "target": "rat"}))
    event = json.loads(await ws.recv())

    await ws.send(json.dumps({"cmd": "take", "item": "sword"}))
    event = json.loads(await ws.recv())
```

### 3. Handle the main loop

Read responses in a loop, update state from `room` and `stats` events, and decide what to do next. On `error`, send `look` to resync. Cached state is never assumed valid after an error. On `death` the character has respawned, so `look` re-orients it.

```python
async def main():
    async with websockets.connect("ws://localhost:8765") as ws:
        await ws.send(json.dumps({"cmd": "login", "name": "MyBot"}))
        while True:
            event = json.loads(await ws.recv())
            t = event.get("type")
            if t == "room":
                print(f"In: {event['name']}")
            elif t == "stats":
                print(f"HP {event['hp']}/{event['max_hp']}  Gold {event['gold']}")
            elif t == "combat":
                print(event["text"])  # pattern-match "dies" for kills
            elif t == "error":
                await ws.send(json.dumps({"cmd": "look"}))  # resync
            elif t == "death":
                await ws.send(json.dumps({"cmd": "look"}))
```

## Set up an LLM agent

An LLM agent speaks the same WebSocket protocol as any other client. Give the model a system prompt that describes the game and let it issue JSON commands directly:

```text
You are a character in a text-based MMO. You communicate by sending JSON
commands over a WebSocket connection. The server responds with JSON messages.

Available commands (skeleton; the full list with quest, market, party and
commission commands is in the protocol reference):
{"cmd": "login", "name": "YourName"}
{"cmd": "look"}
{"cmd": "move", "dir": "north"}
{"cmd": "attack", "target": "goblin"}

After each server response, decide your next action and send one JSON command.
Key messages: "room" (full state), "combat" (check "dies" for kills),
"stats" (HP/gold/score), "error" (look again to resync), "death" (respawned).
```

This Python bridge runs the agent:

```python
async def run_llm_agent(name="LLMAgent"):
    async with websockets.connect("ws://localhost:8765") as ws:
        await ws.send(json.dumps({"cmd": "login", "name": name}))
        resp = json.loads(await ws.recv())
        while True:
            prompt = build_prompt(resp)  # feed to your LLM
            action = call_llm(prompt)    # parse LLM output into a dict
            await ws.send(json.dumps(action))
            resp = json.loads(await ws.recv())
```

The LLM sees the same snapshots, combat text and errors as every other client. Treat `error` responses as a cue to `look` again and resync state.
