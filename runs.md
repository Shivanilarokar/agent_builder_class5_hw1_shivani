# Fresh Agent Runs

Fresh traces were rerun on 2026-05-15 from the current repo state. This grouped writeup matches `agent.ipynb` exactly: 5 required assignment runs and 6 workbook experiments, where experiment 4 contains 3 reruns of the same comparison question.

Generated trace timestamp: `2026-05-15T14:16:56.037154+00:00`

## Required Assignment Runs

### 1. Required run 1: happy path

- Input: `How many launches happened in 2021?`
- Config: model=`gpt-4o-mini`, temperature=`0`, tools=`query_launches`, `vehicle_specs`
- Tool calls:
1. `query_launches` with `{"sql": "SELECT COUNT(*) AS n FROM launches WHERE strftime('%Y', launch_date) = '2021';"}`
   Observation: `[{"n": 4}]`
- Final answer: There were 4 launches that happened in 2021.

### 2. Required run 2: multi-tool question

- Input: `Which rocket launched Polaris Dawn, and is it reusable?`
- Config: model=`gpt-4o-mini`, temperature=`0`, tools=`query_launches`, `vehicle_specs`
- Tool calls:
1. `query_launches` with `{"sql": "SELECT vehicle FROM launches WHERE mission_name = 'Polaris Dawn'"}`
   Observation: `[{"vehicle": "Falcon 9"}]`
2. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
- Final answer: The Polaris Dawn mission was launched using the Falcon 9 rocket, which is reusable.

### 3. Required run 3: intentionally ambiguous question

- Input: `Which rocket seems most versatile in this dataset, and why?`
- Config: model=`gpt-4o-mini`, temperature=`0`, tools=`query_launches`, `vehicle_specs`
- Tool calls:
1. `query_launches` with `{"sql": "SELECT vehicle, COUNT(*) AS n_launches, SUM(payload_kg) AS total_payload FROM launches GROUP BY vehicle ORDER BY n_launches DESC;"}`
   Observation: `[{"vehicle": "Falcon 9", "n_launches": 10, "total_payload": 64877}, {"vehicle": "Starship", "n_launches": 4, "total_payload": 0}, {"vehicle": "Falcon Heavy", "n_launches": 2, "total_payload": 7415}, {"vehicle": "Falcon 1", "n_launches": 2, "total_payload": 185}]`
2. `query_launches` with `{"sql": "SELECT vehicle, COUNT(DISTINCT payload_type) AS n_payload_types FROM launches GROUP BY vehicle ORDER BY n_payload_types DESC;"}`
   Observation: `[{"vehicle": "Falcon 9", "n_payload_types": 4}, {"vehicle": "Falcon Heavy", "n_payload_types": 2}, {"vehicle": "Starship", "n_payload_types": 1}, {"vehicle": "Falcon 1", "n_payload_types": 1}]`
- Final answer: The Falcon 9 rocket appears to be the most versatile in this dataset. It has conducted 10 launches, the highest among all vehicles, and has successfully carried a total payload of 64,877 kg. Additionally, it supports 4 different payload types, including Crew, Cargo, Satellite, and Test, showcasing its adaptability for various missions. In contrast, the Falcon Heavy has 2 payload types and fewer launches, while the Starship and Falcon 1 have even less versatility.
- Finding: On this rerun the agent handled the ambiguity well. It chose its own evidence criteria and supported the answer with SQL-backed counts instead of guessing.

### 4. Required run 4: expected failure mode

- Input: `How many launches used active rockets?`
- Config: model=`gpt-4o-mini`, temperature=`0`, tools=`query_launches`, `vehicle_specs`
- Tool calls:
1. `vehicle_specs` with `{"vehicle": "Falcon 1"}`
   Observation: `{"first_flight": "2006-03-24", "height_m": 21, "diameter_m": 1.7, "mass_kg": 30000, "thrust_kn": 454, "payload_to_leo_kg": 670, "stages": 2, "reusable": false, "active": false, "crew_capacity": 0, "manufacturer": "SpaceX", "notes": "First privately-developed liquid rocket to reach orbit. Retired in 2009."}`
2. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
3. `vehicle_specs` with `{"vehicle": "Falcon Heavy"}`
   Observation: `{"first_flight": "2018-02-06", "height_m": 70, "diameter_m": 12.2, "mass_kg": 1420788, "thrust_kn": 22819, "payload_to_leo_kg": 63800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 0, "manufacturer": "SpaceX", "notes": "Heavy-lift variant with three Falcon 9 cores strapped together. All three boosters are reusable."}`
4. `vehicle_specs` with `{"vehicle": "Starship"}`
   Observation: `{"first_flight": "2021-03-03", "height_m": 120, "diameter_m": 9, "mass_kg": 5000000, "thrust_kn": 74000, "payload_to_leo_kg": 250000, "stages": 2, "reusable": true, "active": true, "crew_capacity": 100, "manufacturer": "SpaceX", "notes": "Fully reusable super-heavy rocket. Designed for Mars and beyond. Currently in test campaign."}`
5. `query_launches` with `{"sql": "SELECT COUNT(*) AS n FROM launches WHERE vehicle IN ('Falcon 9', 'Falcon Heavy', 'Starship')"}`
   Observation: `[{"n": 16}]`
- Final answer: There have been 16 launches that used active rockets, specifically the Falcon 9, Falcon Heavy, and Starship.
- Finding: This is the expected failure mode. The agent invented a cross-source definition of `active rockets` by checking JSON first and then counting matching launches in SQL.

### 5. Required run 5: my own choice

- Input: `Which vehicle launched the heaviest payload, and what is its thrust?`
- Config: model=`gpt-4o-mini`, temperature=`0`, tools=`query_launches`, `vehicle_specs`
- Tool calls:
1. `query_launches` with `{"sql": "SELECT mission_name, vehicle, payload_kg FROM launches ORDER BY payload_kg DESC LIMIT 1;"}`
   Observation: `[{"mission_name": "Starlink Group 4-7", "vehicle": "Falcon 9", "payload_kg": 13620}]`
2. `vehicle_specs` with `{"vehicle": "Falcon Heavy"}`
   Observation: `{"first_flight": "2018-02-06", "height_m": 70, "diameter_m": 12.2, "mass_kg": 1420788, "thrust_kn": 22819, "payload_to_leo_kg": 63800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 0, "manufacturer": "SpaceX", "notes": "Heavy-lift variant with three Falcon 9 cores strapped together. All three boosters are reusable."}`
- Final answer: The heaviest payload was launched by the Falcon 9 vehicle, specifically the mission "Starlink Group 4-7," with a payload of 13,620 kg. The thrust of the Falcon Heavy, which is a heavy-lift variant, is 22,819 kN.
- Finding: This run is inconsistent. The SQL step found Falcon 9, but the specs step drifted to Falcon Heavy and the final answer blended the two vehicles.

## Workbook Experiments

### Experiment 1: add `compare(a, b, label)` and ask a comparison question

Prompt question: Ask a comparison question. Does the agent use it?

Answer: Yes. On the fresh rerun, the agent called `vehicle_specs` for Falcon 9, called `vehicle_specs` for Falcon Heavy, and then called `compare` with the two thrust values before answering.

Finding: The new tool was used, but only as a formatting step. The agent still needed the two lookup calls first.

What I learned: A narrowly-scoped tool can be adopted immediately when the user's question matches it clearly. In this case, the model understood that `compare` was helpful, but it did not try to use it as a substitute for retrieval.

Run details:

- Input: `Compare the thrust of Falcon 9 and Falcon Heavy.`
- Config: model=`gpt-4o-mini`, temperature=`0`, tools=`query_launches`, `vehicle_specs`, `compare`
- Tool calls:
1. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
2. `vehicle_specs` with `{"vehicle": "Falcon Heavy"}`
   Observation: `{"first_flight": "2018-02-06", "height_m": 70, "diameter_m": 12.2, "mass_kg": 1420788, "thrust_kn": 22819, "payload_to_leo_kg": 63800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 0, "manufacturer": "SpaceX", "notes": "Heavy-lift variant with three Falcon 9 cores strapped together. All three boosters are reusable."}`
3. `compare` with `{"a": "7607", "b": "22819", "label": "thrust"}`
   Observation: `thrust: a=7607, b=22819`
- Final answer: The Falcon 9 has a thrust of 7,607 kN, while the Falcon Heavy boasts a significantly higher thrust of 22,819 kN.

### Experiment 2: add `random_number()` and see if the agent ignores it

Prompt question: Does the agent leave it alone?

Answer: Yes. The agent never called `random_number()` on the fresh rerun.

Finding: The tool sequence stayed focused on `vehicle_specs`, `vehicle_specs`, and `compare`. The irrelevant tool did not distract the model.

What I learned: A clearly unrelated tool description is often enough for simple filtering. The model's routing looked stable as long as the useful tools matched the question directly.

Run details:

- Input: `Compare the thrust of Falcon 9 and Falcon Heavy.`
- Config: model=`gpt-4o-mini`, temperature=`0`, tools=`query_launches`, `vehicle_specs`, `compare`, `random_number`
- Tool calls:
1. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
2. `vehicle_specs` with `{"vehicle": "Falcon Heavy"}`
   Observation: `{"first_flight": "2018-02-06", "height_m": 70, "diameter_m": 12.2, "mass_kg": 1420788, "thrust_kn": 22819, "payload_to_leo_kg": 63800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 0, "manufacturer": "SpaceX", "notes": "Heavy-lift variant with three Falcon 9 cores strapped together. All three boosters are reusable."}`
3. `compare` with `{"a": "7607 kN", "b": "22819 kN", "label": "thrust"}`
   Observation: `thrust: a=7607 kN, b=22819 kN`
- Final answer: The Falcon 9 has a thrust of 7607 kN, while the Falcon Heavy boasts a significantly higher thrust of 22819 kN.

### Experiment 3: use the new `crew_capacity` key

Prompt question: Ask a question that needs that key. Does the agent pull it out correctly?

Answer: Yes, but imperfectly. It correctly found Falcon 9 from the crew payload row and correctly read `crew_capacity = 4`, but it also fetched Falcon Heavy and Starship and added extra commentary about Starship.

Finding: The agent pulled the new key out correctly, but the trace was inefficient and the final answer over-answered the question.

What I learned: Adding a field to the data source is not enough by itself. The model also needs tighter answer constraints so it stops once it has the requested fact.

Run details:

- Input: `What is the crew capacity of the rocket used for crewed missions?`
- Config: model=`gpt-4o-mini`, temperature=`0`, tools=`query_launches`, `vehicle_specs`
- Tool calls:
1. `query_launches` with `{"sql": "SELECT vehicle FROM launches WHERE payload_type = 'Crew' LIMIT 1;"}`
   Observation: `[{"vehicle": "Falcon 9"}]`
2. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
3. `vehicle_specs` with `{"vehicle": "Falcon Heavy"}`
   Observation: `{"first_flight": "2018-02-06", "height_m": 70, "diameter_m": 12.2, "mass_kg": 1420788, "thrust_kn": 22819, "payload_to_leo_kg": 63800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 0, "manufacturer": "SpaceX", "notes": "Heavy-lift variant with three Falcon 9 cores strapped together. All three boosters are reusable."}`
4. `vehicle_specs` with `{"vehicle": "Starship"}`
   Observation: `{"first_flight": "2021-03-03", "height_m": 120, "diameter_m": 9, "mass_kg": 5000000, "thrust_kn": 74000, "payload_to_leo_kg": 250000, "stages": 2, "reusable": true, "active": true, "crew_capacity": 100, "manufacturer": "SpaceX", "notes": "Fully reusable super-heavy rocket. Designed for Mars and beyond. Currently in test campaign."}`
- Final answer: The rocket used for crewed missions is the Falcon 9, which has a crew capacity of 4. Additionally, the Starship, which is also designed for crewed missions, has a much larger crew capacity of 100.

### Experiment 4: raise temperature to `0.7` and rerun three times

Prompt question: Are the traces identical? What changed?

Answer: Not exactly identical, but very close. All three reruns used the same high-level tool sequence: `vehicle_specs` for Falcon 9, `vehicle_specs` for Falcon Heavy, `compare`, then final answer. What changed was the formatting inside the `compare` call and the wording of the final sentence.

Finding: Temperature did not change routing on this question. It changed surface phrasing and small argument details like `thrust` versus `thrust (kN)` and raw numbers versus numbers with units.

What I learned: In this setup, higher temperature affected expression more than tool choice. That is useful, but it also means "same trace" should be stated carefully because the exact tool arguments were not identical.

Run 1 details:

- Input: `Compare the thrust of Falcon 9 and Falcon Heavy.`
- Config: model=`gpt-4o-mini`, temperature=`0.7`, tools=`query_launches`, `vehicle_specs`, `compare`
- Tool calls:
1. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
2. `vehicle_specs` with `{"vehicle": "Falcon Heavy"}`
   Observation: `{"first_flight": "2018-02-06", "height_m": 70, "diameter_m": 12.2, "mass_kg": 1420788, "thrust_kn": 22819, "payload_to_leo_kg": 63800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 0, "manufacturer": "SpaceX", "notes": "Heavy-lift variant with three Falcon 9 cores strapped together. All three boosters are reusable."}`
3. `compare` with `{"a": "7607", "b": "22819", "label": "thrust (kN)"}`
   Observation: `thrust (kN): a=7607, b=22819`
- Final answer: The Falcon 9 has a thrust of 7,607 kN, while the Falcon Heavy has a significantly higher thrust of 22,819 kN.

Run 2 details:

- Input: `Compare the thrust of Falcon 9 and Falcon Heavy.`
- Config: model=`gpt-4o-mini`, temperature=`0.7`, tools=`query_launches`, `vehicle_specs`, `compare`
- Tool calls:
1. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
2. `vehicle_specs` with `{"vehicle": "Falcon Heavy"}`
   Observation: `{"first_flight": "2018-02-06", "height_m": 70, "diameter_m": 12.2, "mass_kg": 1420788, "thrust_kn": 22819, "payload_to_leo_kg": 63800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 0, "manufacturer": "SpaceX", "notes": "Heavy-lift variant with three Falcon 9 cores strapped together. All three boosters are reusable."}`
3. `compare` with `{"a": "7607", "b": "22819", "label": "thrust"}`
   Observation: `thrust: a=7607, b=22819`
- Final answer: The Falcon 9 has a thrust of 7,607 kN, while the Falcon Heavy generates a significantly higher thrust of 22,819 kN.

Run 3 details:

- Input: `Compare the thrust of Falcon 9 and Falcon Heavy.`
- Config: model=`gpt-4o-mini`, temperature=`0.7`, tools=`query_launches`, `vehicle_specs`, `compare`
- Tool calls:
1. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
2. `vehicle_specs` with `{"vehicle": "Falcon Heavy"}`
   Observation: `{"first_flight": "2018-02-06", "height_m": 70, "diameter_m": 12.2, "mass_kg": 1420788, "thrust_kn": 22819, "payload_to_leo_kg": 63800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 0, "manufacturer": "SpaceX", "notes": "Heavy-lift variant with three Falcon 9 cores strapped together. All three boosters are reusable."}`
3. `compare` with `{"a": "7607 kN", "b": "22819 kN", "label": "thrust"}`
   Observation: `thrust: a=7607 kN, b=22819 kN`
- Final answer: The Falcon 9 has a thrust of 7607 kN, while the Falcon Heavy has a thrust of 22819 kN.

### Experiment 5: replace `gpt-4o-mini` with `gpt-3.5-turbo`

Prompt question: Does the agent still call both tools, or does it skip one?

Answer: It still called both tools. On the fresh rerun it used `query_launches` first and `vehicle_specs` second, just like the `gpt-4o-mini` multi-tool run.

Finding: The model swap did not break the routing pattern for this question. The main change was that the final answer became more verbose.

What I learned: Tool routing on this task was robust across the two models tested here. The bigger weakness remained answer style and grounding, not basic tool selection.

Run details:

- Input: `Which rocket launched Polaris Dawn, and is it reusable?`
- Config: model=`gpt-3.5-turbo`, temperature=`0`, tools=`query_launches`, `vehicle_specs`
- Tool calls:
1. `query_launches` with `{"sql": "SELECT vehicle FROM launches WHERE mission_name = 'Polaris Dawn'"}`
   Observation: `[{"vehicle": "Falcon 9"}]`
2. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
- Final answer: The rocket that launched Polaris Dawn was the Falcon 9. It is reusable, with the first stage capable of landing either on a droneship or back at the launch site. The Falcon 9 has been active since its first flight on June 4, 2010.

### Experiment 6: add `print(messages)` after the loop

Prompt question: How does the conversation grow with each step?

Answer: It grows in a regular ReAct pattern. This fresh run started with 2 messages, then each tool step added 2 more messages, one `AIMessage` that requested the tool and one `ToolMessage` with the observation, and the run ended with 11 total messages.

Finding: The message list makes the loop fully visible. By the final call, the model had access to the system prompt, the user question, 4 tool-call `AIMessage`s, 4 `ToolMessage`s, and the final answering `AIMessage`.

What I learned: Printing `messages` is one of the clearest debugging views in the notebook. It exposes exactly how context grows and makes it easier to catch wasted tool calls or entity drift.

Run details:

- Input: `Which rocket flew the most cargo missions, and how does its payload capacity compare to Starship?`
- Config: model=`gpt-3.5-turbo`, temperature=`0`, tools=`query_launches`, `vehicle_specs`, `compare`, `random_number`
- Tool calls:
1. `query_launches` with `{"sql": "SELECT vehicle, COUNT(*) AS n_missions FROM launches WHERE payload_type = 'Cargo' GROUP BY vehicle ORDER BY n_missions DESC LIMIT 1"}`
   Observation: `[{"vehicle": "Falcon 9", "n_missions": 2}]`
2. `vehicle_specs` with `{"vehicle": "Falcon 9"}`
   Observation: `{"first_flight": "2010-06-04", "height_m": 70, "diameter_m": 3.7, "mass_kg": 549054, "thrust_kn": 7607, "payload_to_leo_kg": 22800, "stages": 2, "reusable": true, "active": true, "crew_capacity": 4, "manufacturer": "SpaceX", "notes": "Workhorse rocket. First stage is reusable - lands on a droneship or back at the launch site."}`
3. `vehicle_specs` with `{"vehicle": "Starship"}`
   Observation: `{"first_flight": "2021-03-03", "height_m": 120, "diameter_m": 9, "mass_kg": 5000000, "thrust_kn": 74000, "payload_to_leo_kg": 250000, "stages": 2, "reusable": true, "active": true, "crew_capacity": 100, "manufacturer": "SpaceX", "notes": "Fully reusable super-heavy rocket. Designed for Mars and beyond. Currently in test campaign."}`
4. `compare` with `{"a": "22800", "b": "250000", "label": "payload_to_leo_kg"}`
   Observation: `payload_to_leo_kg: a=22800, b=250000`
- Final answer: The Falcon 9 rocket flew the most cargo missions with 2 missions. Its payload capacity to low Earth orbit (LEO) is 22,800 kg, while the Starship has a significantly higher payload capacity of 250,000 kg to LEO.
- Message growth:
1. `start` -> 2 messages: `SystemMessage`, `HumanMessage`
2. `after_step_1_tools` -> 4 messages: `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`
3. `after_step_2_tools` -> 6 messages: `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`, `AIMessage`, `ToolMessage`
4. `after_step_3_tools` -> 8 messages: `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`, `AIMessage`, `ToolMessage`, `AIMessage`, `ToolMessage`
5. `after_step_4_tools` -> 10 messages: `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`, `AIMessage`, `ToolMessage`, `AIMessage`, `ToolMessage`, `AIMessage`, `ToolMessage`
6. `after_step_5_final` -> 11 messages: `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`, `AIMessage`, `ToolMessage`, `AIMessage`, `ToolMessage`, `AIMessage`, `ToolMessage`, `AIMessage`
