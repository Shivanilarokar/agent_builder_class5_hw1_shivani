# Agent Builder: NL-to-SQL Pipeline + ReAct Agent

Two notebooks. Run them in order. The first builds a fixed pipeline
that translates English to SQL. The second turns it into a real
ReAct agent that can choose between two tools.

## Architecture diagrams

**Class 1 - the pipeline** (`diagrams/pipeline_architecture.drawio.png`)

![Pipeline](diagrams/pipeline_architecture.drawio.png)

**Class 2 - the agent** (`diagrams/agent_architecture.drawio.png`)

![Agent](diagrams/agent_architecture.drawio.png)

Open the `.drawio` files in <https://app.diagrams.net> or the draw.io
desktop app to edit them.

## Notebooks

| Order | Notebook                | What it teaches                                           |
|-------|-------------------------|-----------------------------------------------------------|
| 1     | `nl_sql_pipeline.ipynb` | Fixed pipeline: question -> SQL -> answer. Three prompt versions measured against a test suite. The hard lesson on domain terms. |
| 2     | `agent.ipynb`           | Same data + a second source. Build a multi-tool ReAct agent by hand. The LLM picks the tool. |

## What's in this repo

```
nl_sql_pipeline.ipynb    Class 1 - the pipeline
agent.ipynb              Class 2 - the agent
spacex_launches.db       SQLite database (18 SpaceX missions) - used by both
seed.sql                 SQL to recreate the database
schema.md                schema description for the LLM
                         (column meanings + allowed values + domain terms + few-shot)
vehicle_specs.json       rocket specs (thrust, height, reusability...)
                         used as the agent's second data source
diagrams/                draw.io source + PNG exports for both architectures
pyproject.toml           uv project file (so `uv add ...` works)
README.md                this file
```

## Setup

You need:

1. **`uv`** to manage Python and packages. Install once:
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   Windows: see <https://docs.astral.sh/uv/getting-started/installation/>.

2. **An OpenAI API key** with at least a few cents of credit. Create
   one at <https://platform.openai.com/api-keys>. The notebooks prompt
   for it on first run (the input is hidden as you type).

## Run

```bash
git clone https://github.com/fnusatvik07/agentbuilder-class4-nlsql.git
cd agentbuilder-class4-nlsql

# install jupyter and the LangChain packages (one-time)
uv add jupyter langchain-openai langchain-core pandas

# class 1 - the pipeline
uv run jupyter lab nl_sql_pipeline.ipynb

# class 2 - the agent (run this AFTER class 1)
uv run jupyter lab agent.ipynb
```

## Fresh run findings

Fresh traces were rerun on 2026-05-15 from the current repo state. This
writeup now matches the notebook structure exactly: 5 required assignment
runs and 6 workbook experiments, with experiment 4 containing 3 reruns of
the same comparison question. The detailed traces are saved in `runs.md`.

### Key findings from the 5 assignment runs

- The happy-path SQL question stayed clean: one `query_launches` call and a
  correct final answer of 4 launches in 2021.
- The Polaris Dawn question showed the intended multi-tool behavior: SQL
  first to recover `Falcon 9`, then `vehicle_specs` to confirm
  `reusable=true`.
- The ambiguous `most versatile` question worked better than I expected. The
  agent chose its own SQL evidence, using launch counts, total payload, and
  payload-type diversity instead of giving a vague opinion.
- The `active rockets` question still showed the workbook's expected failure
  mode. The agent invented a cross-source definition by checking
  `active=true` in JSON and then counting launches for those vehicles in SQL.
- The heaviest-payload question remained the clearest factual failure. The
  SQL step found Falcon 9, but the specs step drifted to Falcon Heavy and
  the final answer blended both vehicles.

### Workbook experiment answers

#### Experiment 1

Question: Ask a comparison question. Does the agent use it?

Answer: Yes. The agent called `vehicle_specs` for Falcon 9, called
`vehicle_specs` for Falcon Heavy, and then called `compare` before
answering. The new tool was used exactly for the comparison step, not
ignored.

#### Experiment 2

Question: Add `random_number()`. Does the agent leave it alone?

Answer: Yes. On the fresh rerun the agent never called `random_number()` at
all. It stayed on the useful path of `vehicle_specs`, `vehicle_specs`, then
`compare`.

#### Experiment 3

Question: Add a new key `crew_capacity`. Ask a question that needs that key.
Does the agent pull it out correctly?

Answer: Yes, but imperfectly. It correctly found Falcon 9 from the crew
mission row and correctly read `crew_capacity = 4`, but it also fetched
Falcon Heavy and Starship and added extra commentary that the question did
not ask for. So the retrieval was right, but the stopping behavior was weak.

#### Experiment 4

Question: Drop temperature from `0` to `0.7` and rerun the comparison
question three times. Are the traces identical? What changed?

Answer: Not exactly identical, but very close. All three reruns used the
same high-level tool sequence, `vehicle_specs` for Falcon 9,
`vehicle_specs` for Falcon Heavy, `compare`, then final answer. What
changed was the formatting inside the `compare` call, such as `thrust`
versus `thrust (kN)` and raw numbers versus numbers with units, plus the
wording of the final sentence.

#### Experiment 5

Question: Replace `gpt-4o-mini` with `gpt-3.5-turbo` and run the multi-tool
question. Does the agent still call both tools, or does it skip one?

Answer: It still called both tools. On the fresh rerun it used
`query_launches` first and `vehicle_specs` second, just like the
`gpt-4o-mini` version. The main difference was a more verbose final answer,
not a routing failure.

#### Experiment 6

Question: Add `print(messages)` after the loop. How does the conversation
grow with each step?

Answer: It grows in a regular ReAct pattern. The run started with 2
messages, then each tool step added 2 more messages, one `AIMessage` for
the tool request and one `ToolMessage` for the observation, and the run
ended with 11 total messages. That makes the growth of context easy to
inspect step by step.

## What I learned 

### Summary Across All Runs

Across the 5 assignment runs and 6 workbook experiments, the clearest
pattern was that this agent is stronger at choosing tools than it is at
staying perfectly grounded in the final answer. On straightforward questions
it behaved well: it answered that there were 4 launches in 2021, correctly
identified Polaris Dawn as a Falcon 9 mission, and confirmed that Falcon 9
is reusable by doing the intended SQL-first, specs-second flow. On the more
open-ended `most versatile` question, it was better than expected because it
did not just improvise language; it actually chose evidence from the
dataset, using launch counts, total payload, and payload-type diversity to
justify Falcon 9. The tradeoff is that this flexibility also created failure
modes on harder questions: for `active rockets` it invented a cross-source
definition that sounded reasonable but was not native to the SQL table, and
for the heaviest-payload question it mixed Falcon 9's payload result with
Falcon Heavy's thrust and still produced a confident sentence.

The 6 workbook experiments made the agent's strengths and weaknesses even
clearer. In experiment 1, the answer to "Does the agent use `compare`?" was
yes: it fetched Falcon 9 and Falcon Heavy first, then used `compare` before
answering that Falcon 9 has 7,607 kN of thrust and Falcon Heavy has 22,819
kN. In experiment 2, the answer to "Does it leave `random_number()` alone?"
was also yes: it ignored the irrelevant tool completely. In experiment 3,
the answer to "Does it pull out the new `crew_capacity` key correctly?" was
yes, but with an important caveat: it correctly returned Falcon 9 with crew
capacity 4, yet it still wandered into extra lookups and added an
unrequested Starship comparison. That is the recurring tradeoff in this
notebook: the agent can retrieve the right fact, but it is not always
disciplined about stopping once it has enough evidence.

Experiments 4, 5, and 6 show how stable the routing is and where variation
actually appears. At temperature `0.7`, the three reruns were not exactly
identical, but they kept the same high-level action sequence of
`vehicle_specs`, `vehicle_specs`, `compare`, then final answer; what changed
was the formatting of the `compare` arguments and the wording of the final
sentence. After swapping `gpt-4o-mini` for `gpt-3.5-turbo`, the agent still
called both tools on the multi-tool question and still returned the correct
core answer that Polaris Dawn used Falcon 9 and that Falcon 9 is reusable,
just with a longer explanation. Finally, adding `print(messages)` made the
internal loop easy to audit: the conversation grew from 2 messages at the
start to 11 messages at the end, with each tool step adding one
`AIMessage` and one `ToolMessage`. The overall lesson from all of these runs
is that the agent already has a solid tool-selection instinct, but it still
needs stronger grounding and stopping rules so that correct retrieval turns
into consistently correct final answers.



### 1. Where did the agent surprise you?

The biggest positive surprise was the ambiguous `most versatile` run. I
expected a vague answer, but the agent chose concrete SQL evidence on its
own and defended Falcon 9 with launch counts, payload totals, and
payload-type variety. The most interesting negative surprise was still the
heaviest-payload run. It found Falcon 9 correctly in SQL, then drifted to
Falcon Heavy for the specs lookup and produced a polished but internally
inconsistent final answer.

### 2. What did you change from the workbook defaults, and why?

  For the workbook rerun, I kept the manual ReAct agent structure the same and evaluated
  the notebook in its intended grouped format: 6 experiments total, with experiment 4
  containing 3 temperature reruns of the same comparison question. The main additions
  were two new tools: compare(a, b, label), described as a compact formatter for two
  values the agent has already looked up, and random_number(), described as an unrelated
  random integer tool that the agent should never need for SpaceX analysis. I also kept
  the added crew_capacity field in vehicle_specs.json, the gpt-3.5-turbo model swap for
  the multi-tool check, and the print(messages) loop variant so I could inspect message
  growth inside the ReAct trace. 
  I wanted the runs to reflect the agent's real behavior as-is, including useful
  successes like correct tool routing and useful failures like the Falcon 9/Falcon Heavy
  mix-up and the over-answer on crew capacity. The reason for keeping those changes
  visible was to measure not just whether the agent can use new tools and fields, but
  also how reliably it chooses tools, stops at the right time, and stays grounded in its
  final answer.

### 3. What is one thing you would do differently next time?

Next time I would add a grounding check between the last tool result and the
final answer. The heaviest-payload run shows that the agent can recover the
right entity and still drift before it answers, so I would force the final
response to stay tied to the most recent relevant observation. I would also
add a stricter stopping rule for questions like crew capacity so the agent
stops once it has the requested fact. That would reduce unnecessary lookups
and extra commentary without changing the notebook architecture.

### 4. What did the extra workbook experiments teach you overall?

The extra workbook experiments taught me that tool routing is stronger than
answer discipline in this notebook. The agent used `compare` when it should,
ignored `random_number()` when it should, and kept the same high-level
action pattern even at temperature `0.7` and after the model swap to
`gpt-3.5-turbo`. The weaker part came after fact collection: the
crew-capacity run over-answered, and the heaviest-payload run mixed evidence
from two different vehicles. My main takeaway is that the agent already
knows which tools to call reasonably well, but it still needs tighter
constraints on when to stop and how to compose the final answer from the
evidence it gathered.
