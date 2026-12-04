# ECE 309 Final Project — Skills, Memory, and Command Policy
**Author:** Scarlett Nguyen
**Unity ID:** smnguye3
**Student ID:** 200585699

## 1. Overview

This project further develops the MiniHarness developed fronm the past projects this semester. It will be adding persistent memory, context management, command policies, and skill management.

## 2. Implementations

1. include/util/min_heap.h (MinHeap and Top-K)
2. include/util/lru_cache.h (LRU Cache)
3. src/memory/memory_index.cpp (MemoryIndex)
4. src/memory/context_builder.cpp (Context Builder)
5. src/policy/policies.cpp (Command Policies)
6. src/policy/policy_chain.cpp (PolicyChain)
7. src/skills/dep_graph.cpp (Dependency Graph)
8. src/skills/skill_index.cpp (SkillIndex)
9. tests/final/test_final.cpp (Tests)
10. docs/design-log-final.md (Design Log)

Bonus:
11.include/memory/memory_index_h (AVL Tree)

The final project's remaining provided harness starter  files are unchanged.

## 3. P2 and P3 Integration

Project 2 allows for conversations to be held, while project 3 allows the model to use tools.

The following files are copied over from the earlier projects:

1. include/core/conversation.h
2. include/core/sentinel_scanner.h
3. src/core/conversation.cpp
4. src/core/sentinel_scanner.cpp
5. include/tools/tool_registry.h
6. src/tools/tool_registry.cpp
7. src/tools/workspace.cpp
8. src/tools/calculator_eval.cpp

The following are excluded due to the starter version being newer:
- message.h
- tool.h
- builtin_tools.
- harness
- main.cpp

The project can also be configured using instructor's reference implementations, but in this case, I will be using my personal submissions. 

To configure with instructor version's: 
```bash
cmake -S . -B build -DUSE_P2_REFERENCE=ON -DUSE_P3_REFERENCE=ON
```

## 4. Initializing

```bash
wsl
sudo apt update
sudo apt install build-essential cmake
cd ./<project_location>
rm -rf build # Removes any old builds 
```

## 5. Compilation

Configure the project:
```bash
cmake -S . -B build -DMH_WERROR=ON
```

Compile the project:
```bash
cmake --build build -j4
```

## 6. Testing

Run the previous project tests:
```bash
./build/test_p2
./build/test_loop
```

Run the final project implemented tests:
```bash
./build/test_final
```

Run all the automated tests, including end-to-end integration tests:
```bash
ctest --test-dir build --output-on-failure
```

Individual components can also be tested separately if desired:
```bash
./build/test_final heap_
./build/test_final lru_
./build/test_final bst_
./build/test_final ctx_
./build/test_final pol_
./build/test_final graph_
./build/test_final index_
```

## 7. Running the Harness

All demonstrations: 
```bash
./build/miniharness --script scripts/memory_demo.script     
./build/miniharness --script scripts/policy_demo.script     
./build/miniharness --script scripts/skills_demo.script     
./build/miniharness --script scripts/context_demo.script --context-budget 1450 --keep-recent 2
./build/miniharness --script scripts/memory_demo.script --memory my_memories.txt 
```

Verify all end-to-end sessions:
```bash
bash tests/e2e/run_e2e.sh build/miniharness
```

### Memory Demonstration

Storing, retrieving, and managing memories:
(Manual Input)
```bash
./build/miniharness --script scripts/memory_demo.script
```

(Automatic)
```bash
./build/miniharness --script scripts/memory_demo.script < tests/e2e/memory_demo.input
```

**Expected I/O**:
you> remember three things
-----------------------------------------------------------
assistant> I'll remember those.<|tool_call|>{"id":"m1","name":"remember","arguments":{"text":"Project demo is on Dec 3 in EB2"}}<|/tool_call|><|tool_call|>{"id":"m2","name":"remember","arguments":{"text":"Sina prefers email over the forum"}}<|/tool_call|><|tool_call|>{"id":"m3","name":"remember","arguments":{"text":"The demo needs a laptop with WSL"}}<|/tool_call|>
[tool remember m1 -> ok] remembered m1
[tool remember m2 -> ok] remembered m2
[tool remember m3 -> ok] remembered m3
assistant> Saved three memories.

you> when is the demo?
-----------------------------------------------------------
assistant> Let me check.<|tool_call|>{"id":"r1","name":"recall","arguments":{"query":"when is the demo","k":2}}<|/tool_call|>
[tool recall r1 -> ok] m3: The demo needs a laptop with WSL\nm1: Project demo is on...
assistant> The demo is on Dec 3 in EB2, and you need a laptop with WSL.

you> forget the email one
-----------------------------------------------------------
[tool forget f1 -> ok] forgot m2
[tool forget f2 -> error] no memory m9
[tool list_memories l1 -> ok] m1: Project demo is on Dec 3 in EB2\nm3: The demo needs a la...
assistant> Done. Two memories remain.

you> bye
-----------------------------------------------------------
assistant> Goodbye!
[conversation ended: Stop sentinel detected]

### Command Policy Demonstration

Command permissions, confirmation requests, and rate limiting:
(Manual Input)
```bash
./build/miniharness --script scripts/policy_demo.script
```

(Automatic)
```bash
./build/miniharness --script scripts/policy_demo.script < tests/e2e/policy_demo.input
```

Two (y/n) questions will be prompted. 

**Expected I/O**:
you> list my files
-----------------------------------------------------------
assistant> Listing files.<|tool_call|>{"id":"p1","name":"run_command","arguments":{"program":"ls","args":["-l"]}}<|/tool_call|>
[tool run_command p1 -> ok] [simulated] $ ls -l\n(exit 0; commands are simulated, nothin...
assistant> Here is the listing (simulated).

you> delete the build folder
-----------------------------------------------------------
assistant> Trying the risky ones.<|tool_call|>{"id":"p2","name":"run_command","arguments":{"program":"rm","args":["-r","build"]}}<|/tool_call|><|tool_call|>{"id":"p3","name":"run_command","arguments":{"program":"cat","args":["notes.txt;","rm","x"]}}<|/tool_call|>
[tool run_command p2 -> error] denied by allowlist: 'rm' is not on the allowlist
[tool run_command p3 -> error] denied by patterns: command contains forbidden pattern ";"
assistant> Both were blocked.

you> check git and clean
-----------------------------------------------------------
assistant> Checking git.<|tool_call|>{"id":"p4","name":"run_command","arguments":{"program":"git","args":["status"]}}<|/tool_call|><|tool_call|>{"id":"p5","name":"run_command","arguments":{"program":"make","args":["clean"]}}<|/tool_call|>
[confirm] Run `git status`? (y/n)
you> y
-----------------------------------------------------------
[confirm] Run `make clean`? (y/n)
you> n
-----------------------------------------------------------
[tool run_command p4 -> ok] [simulated] $ git status...
[tool run_command p5 -> error] denied by confirm: the user declined
assistant> git status ran; you declined make clean.

you> run three checks
-----------------------------------------------------------
assistant> A few quick checks.<|tool_call|>{"id":"p6","name":"run_command","arguments":{"program":"echo","args":["hi"]}}<|/tool_call|><|tool_call|>{"id":"p7","name":"run_command","arguments":{"program":"wc","args":["-l","notes.txt"]}}<|/tool_call|><|tool_call|>{"id":"p8","name":"run_command","arguments":{"program":"head","args":["notes.txt"]}}<|/tool_call|>
[tool run_command p6 -> ok] [simulated] $ echo hi\n(exit 0; commands are simulated, noth...
[tool run_command p7 -> ok] [simulated] $ wc -l notes.txt\n(exit 0; commands are simulat...
[tool run_command p8 -> error] denied by ratelimit: rate limit: 5 commands per 60.000000 s
assistant> The third check hit the rate limit (5 commands per minute).

you> bye
-----------------------------------------------------------
assistant> Goodbye!
[conversation ended: Stop sentinel detected]

### Skills Demonstration

Skill searching, dependency loading, and invalid depedency detection:
(Manual Input)
```bash
./build/miniharness --script scripts/skills_demo.script
```

(Automatic)
```bash 
./build/miniharness --script scripts/skills_demo.script < tests/e2e/skills_demo.input
```

**Expected I/O**:
you> make a sales report from a csv
-----------------------------------------------------------
assistant> Searching.<|tool_call|>{"id":"s1","name":"list_skills","arguments":{"query":"csv report table"}}<|/tool_call|>
[tool list_skills s1 -> ok] csv-report: Turn a CSV of sales rows into a formatted summar...
assistant> csv-report fits best. Loading it.<|tool_call|>{"id":"s2","name":"load_skill","arguments":{"name":"csv-report"}}<|/tool_call|>
[tool load_skill s2 -> ok] Loaded 4 skills (dependencies first): read-csv, number-forma...
assistant> I have the steps for the report.

you> what uses number-format? any broken skills?
-----------------------------------------------------------
assistant> Checking.<|tool_call|>{"id":"s3","name":"skill_dependents","arguments":{"name":"number-format"}}<|/tool_call|><|tool_call|>{"id":"s4","name":"load_skill","arguments":{"name":"draft-intro"}}<|/tool_call|><|tool_call|>{"id":"s5","name":"load_skill","arguments":{"name":"release-notes"}}<|/tool_call|><|tool_call|>{"id":"s6","name":"load_skill","arguments":{"name":"csv-report"}}<|/tool_call|>
[tool skill_dependents s3 -> ok] depend on number-format: csv-report table-format
[tool load_skill s4 -> error] cycle: draft-intro -> draft-outline -> draft-intro
[tool load_skill s5 -> error] missing: changelog-format (required by release-notes)
[tool load_skill s6 -> ok] Loaded 4 skills (dependencies first): read-csv, number-forma...
assistant> Two skills are broken: draft-intro has a cycle and release-notes needs a missing skill.

you> bye
-----------------------------------------------------------
assistant> Goodbye!
[conversation ended: Stop sentinel detected]

### Context Management Demonstration

Message selection while considering protected and recent messages:
(Manual Input)
```bash
./build/miniharness --script scripts/context_demo.script --context-budget 1450 --keep-recent 2
```

(Automatic)
```bash
./build/miniharness --script scripts/context_demo.script --context-budget 1450 --keep-recent 2 < tests/e2e/context_demo.input
```

**Expected I/O**:
you> load the style rules
-----------------------------------------------------------
assistant> Loading the style rules.<|tool_call|>{"id":"c1","name":"load_skill","arguments":{"name":"cpp-style"}}<|/tool_call|>
tool load_skill c1 -> ok] Loaded 1 skill (dependencies first): cpp-style\n\n## cpp-sty...
assistant> Got the style rules; they stay pinned in context.

you> explain move constructors in detail please
-----------------------------------------------------------
[context: sent 5 of 6 messages, 1406 tokens]
assistant> Here is a long answer about move constructors: they steal the buffer, set the source pointer to null, and leave the source empty but valid, so its destructor does nothing harmful.

you> and copy assignment?
-----------------------------------------------------------
[context: sent 7 of 8 messages, 1446 tokens]
assistant> Copy assignment must handle self-assignment and free the old buffer only after the new copy succeeds.

you> bye
-----------------------------------------------------------
[context: sent 7 of 10 messages, 1421 tokens]
assistant> Goodbye!
[conversation ended: Stop sentinel detected]

### Persistent Memory

```bash
./build/miniharness --script scripts/memory_demo.script --memory my_memories.txt
```

Run the command twice to demonstrate that memories persist between sessions.

To display the memory:
```bash
cat my_memories.txt
```

### Transcripts

Add to the end of running command line for the demonstrations to save the transcript:
```bash
--save transcript.txt
```

To display transcript:
```bash
cat transcript.txt
```

**Repository structure** (★ = you write or modify; ◆ = copied from your P2/P3; everything else is provided):

```text
├── CMakeLists.txt · README.md · Final_spec.md
├── include/
│   ├── core/       message.h · conversation.h ◆ · sentinel_scanner.h ◆
│   ├── tools/      tool.h · tool_registry.h ◆ · workspace.h · agent_tools.h · ...
│   ├── util/       min_heap.h ★ · lru_cache.h ★ · text.h · number_format.h
│   ├── memory/     memory_index.h ★ (private section) · context_builder.h · memory_store.h
│   ├── policy/     policy.h · policies.h ★ (private sections, optional) · policy_chain.h · audit_log.h
│   ├── skills/     dep_graph.h ★ (private section) · skill_index.h ★ (private section, optional) · skill_catalog.h
│   └── harness/, json/, model/   (as in P3)
├── src/
│   ├── core/       conversation.cpp ◆ · sentinel_scanner.cpp ◆
│   ├── tools/      tool_registry.cpp ◆ · workspace.cpp ◆ · calculator_eval.cpp ◆ · agent_tools.cpp · ...
│   ├── memory/     memory_index.cpp ★ · context_builder.cpp ★ · memory_store.cpp
│   ├── policy/     policies.cpp ★ · policy_chain.cpp ★ · audit_log.cpp
│   ├── skills/     dep_graph.cpp ★ · skill_index.cpp ★ · skill_catalog.cpp · skill_index_linear.cpp
│   ├── util/       text.cpp
│   └── harness/, json/, model/, main.cpp
├── reference/p2/, reference/p3/   instructor references (only with -DUSE_P2/P3_REFERENCE=ON)
├── skills/         sample skill library (three skills are broken on purpose)
├── scripts/        demo sessions: memory_demo, skills_demo, policy_demo, context_demo, + P3's
├── tests/
│   ├── mini_test.h · test_helpers.h   (new helpers: FixedPolicy, ScriptedConfirmer, write_skill)
│   ├── p2/test_p2.cpp · p3/test_loop.cpp   (provided regression tests)
│   ├── final/test_final.cpp ★          your suite
│   └── e2e/                             golden sessions, run by ctest
└── docs/design-log-final.md ★
```

## Bonus
Run:
```bash
./build/test_final bst_
./build/test_final bst_avl_
```