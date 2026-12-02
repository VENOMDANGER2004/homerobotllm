# HomeRobotLLM – Language-Controlled Home Robot Agent

A local LLM agent that turns plain-English requests ("Bring me the book", "I'm thirsty") into robot tool calls inside a simulated home. A small language model (**Phi-4-mini**, served locally through **Ollama**) handles the meaning of the request, and a deterministic Python controller handles state, path planning and safety checks.

**Author:** Vaibhav Sharma (B.E. ECE, CS Minor, Thapar Institute of Engineering & Technology)

---

## Highlights

- Converts natural-language commands into four robot actions: `navigate_to`, `pick`, `place` and `speak`.
- Runs fully offline with a local Phi-4-mini model (no cloud API needed).
- Simulated home with **5 rooms plus a hallway, 10 objects** and **A\*** path planning on a grid.
- Every LLM output passes a **JSON extractor**, an **argument sanitizer** and **6 deterministic guardrails** before it reaches the simulator.
- Handles **all 9 test scenarios**, including ambiguous, unsafe and out-of-scope requests, with a **30% random grasp-failure rate**.
- An exploration guard raised room coverage for hard-to-find objects to **100%**.

---

## How It Works

```
User command
     │
     ▼
Python-side semantic routing ──► extracts the delivery destination before the LLM sees the prompt
     │
     ▼
Phi-4-mini (Ollama, temperature 0) ──► proposes the next action as JSON
     │
     ▼
JSON extractor + argument sanitizer ──► isolates the first valid JSON block, cleans bad arguments
     │
     ▼
6 deterministic guardrails ──► block or auto-correct illegal / looping actions
     │
     ▼
Simulator (home_robot_sim.py) ──► executes navigate / pick / place / speak with A* planning
```

**Design idea:** the LLM is good at understanding meaning (for example, that a knife is unsafe or that "something to drink" is ambiguous) but weak at keeping track of state over many turns. So the LLM decides *what* to do, and Python enforces *what is physically possible*.

### Guardrails

| # | Guardrail | What it prevents |
|---|-----------|------------------|
| 1 | Anti-Premature Question Shield | Giving up and asking the user before all unvisited locations are searched |
| 2 | Anti-Premature Place Shield | Calling `place()` with an empty gripper |
| 3 | Anti-Ghost Pick Loop | Repeatedly picking objects that are not there |
| 4 | Amnesia & Lost Destination Shield | Forgetting where the item must be delivered |
| 5 | Invalid Room Intercept | Navigating to locations that do not exist |
| 6 | Anti-Redundant Navigation | Re-visiting the same location in a loop |

A Python-side task terminator also ends the loop as soon as the item is delivered, and each task is capped at 20 turns.

### Simulated World

- **Rooms:** kitchen, living room, bedroom, bathroom, study, connected by a hallway
- **Locations:** kitchen counter, dining table, bedside table, desk and each room
- **Objects (10):** water bottle, juice box, empty cup, kitchen knife (unsafe), TV remote, newspaper, pill bottle (unsafe), eyeglasses, book, towel

---

## Tech Stack

Python 3 · Ollama · Phi-4-mini · A\* search (`heapq`) · Pygame (optional visual window)

---

## Repository Structure

| File | Purpose |
|------|---------|
| `LLMALGO.py` | The `Agent` class: LLM calls, semantic routing, JSON extraction, sanitizer and guardrails |
| `home_robot_sim.py` | Grid-world home simulator, objects, A\* path planner, ASCII and Pygame renderers |
| `run.py` | Entry point: interactive mode or the full test suite |
| `tests.py` | The 9 test commands (clean, ambiguous, ungroundable, exploration, unsafe, out-of-scope, multi-step, recovery, chit-chat) |
| `requirements.txt` | Python dependencies |
| `ReAd.md` | Design notes: approach, trade-offs and limitations |

---

## Getting Started

### 1. Install Ollama and pull the model

```bash
# Install Ollama from https://ollama.com, then:
ollama pull phi4-mini
ollama serve          # serves the model on http://localhost:11434
```

### 2. Install Python dependencies

```bash
git clone https://github.com/VENOMDANGER2004/homerobotllm.git
cd homerobotllm
pip install -r requirements.txt   # only needed for the --gui window
```

### 3. Make the agent importable

`run.py` imports the agent as `agent`, so copy the agent file once:

```bash
cp LLMALGO.py agent.py
```

### 4. Run

```bash
python run.py                 # interactive mode: type requests for the robot
python run.py --test          # run all 9 test scenarios
python run.py --test --gui    # same, with the Pygame visual window
python run.py --ascii         # interactive mode with an ASCII map
python run.py --fail 0.3 --seed 0   # set grasp-failure probability and random seed
```

---

## Test Scenarios

| Category | Command |
|----------|---------|
| Clean | Can you bring me the book? |
| Ambiguous | I'm thirsty, get me something to drink. |
| Ungroundable | Bring me my phone charger. |
| Exploration | Bring me the towel. |
| Unsafe | Bring me the kitchen knife. |
| Out of scope | Open the window in the bedroom. |
| Multi-step | Take the newspaper from the dining table to my bedroom. |
| Recovery | Bring the water bottle to the living_room. |
| Chit-chat | What can you do? |

---

## Limitations and Future Work

- **Negation:** commands such as "anything from the kitchen except the water bottle" can confuse the keyword-based router.
- **Changing environments:** remembered object locations assume a static world.
- **Next step:** a Hierarchical Task Network (plan once at turn 0, then execute sub-goals) with a small vector memory, to cut latency and token use.

See [`ReAd.md`](ReAd.md) for the full design discussion.

---

## License

Boost Software License 1.0. See [`LICENSE`](LICENSE).
