---
title: "Repurposing Qwen for my honeypots"
url: /2026/11/training-a-small-model-for-my-honeypots/
date: 2026-11-25T16:00:00-05:00
categories: [machine-learning]
description: "What the SSH and database sessions on threat.gg tell me about scanners, and what happened when I trained a small model to keep those conversations going."
draft: true
---

In July 2014 a lot of the traffic to my SSH Pot honeypot came from clients running a single command.

```sh
ssh user@host 'uname'
```

My Go check compared the request payload to `uname`. Both strings printed as `uname` in my log, but the payload had a four-byte length prefix. Once I skipped those bytes the agent wrote back `Linux` and closed the channel. [SSH Pot](https://github.com/joshrendek/sshpot-com) · [My post with the Go code](/2014/07/go-lang-compare-star-ssh-dot-request-dot-type-against-a-string/)

I've wanted to see what happens in an interactive shell when someone types a command I never wrote a handler for. If I can give them a believable answer, what do they type next? That's why I started working on model replies for threat.gg, my project for running honeypots on your own servers.

One of the projects in my early notes was Splunk’s DECEIVE, an SSH honeypot that used an LLM to answer commands. Sai Kiran Reddy Junnuthula and Vibhutesh Kumar Singh tried several models behind it. In one of their tests, they gave `ls` a made-up flag and got an apology back. I’d expect a Linux shell to tell me which option it didn’t recognize. [Splunk’s DECEIVE write-up](https://www.splunk.com/en_us/blog/security/deceive-ai-honeypot-concept.html) · [Junnuthula and Singh’s paper](https://doi.org/10.1109/SMART66937.2025.11389636)

## What the honeypots record {#what-i-get-out-of-answering}

Open a recorded SSH session in threat.gg and you can see what the visitor typed, the working directory, what our decoy sent back and the exit code it returned. For PostgreSQL I can look up the query, the rows we sent and the database profile we used. In one two-hour window I could match all 10,918 generation records to the queries that prompted them.

Before I trained anything, I could already follow a scanner from `nproc` and `lscpu` to a pipeline that ran `nvidia-smi -q` and picked out the product name. The visitor asked which card was in the box. The NVIDIA card in the reply came from our decoy. Over two months this summer I counted 54,613 GPU checks across 24,038 SSH sessions. I could group sessions with the same command sequence and SSH client banner even when the IP changed. I still couldn't tell whether a client wanted the GPU for mining or inference. [Summer SSH campaign report](https://threat.gg/blog/ssh-threat-actors-may-july-2026)

I thought the hardware we advertised might explain why some bots stayed long enough to download something. In October I compared 623 sessions that issued a download command with about 48,700 that stopped. Both groups had seen much the same mix of replies to the CPU and graphics checks. I couldn't tell from that comparison why one group stuck around.

Once I have a file I can search by SHA-256. A backfill turned up over 120,000 links between shell commands and downloaded files, but only 2,201 distinct samples. Pick a sample and you can see which sessions downloaded it, even if each used a different filename.

## Why train a model this small?

By October I'd seen nearly 40,000 distinct command patterns. I can answer `nproc` in a few lines of Go. For commands I hadn't implemented, I wanted one model I could run myself for SSH, Telnet, PostgreSQL and SQL Server. Its replies had to agree with the machine specs in my Go handlers. Calling a hosted model for every unfamiliar command means sending it the session history and waiting on another round trip. For a first SQL query I often can't make the call at all (our service needs at least 1.5 seconds left before it'll try the larger model).

I started with SSH. I already had commands and replies from the larger model, so I used those to train the smaller one. That's the distillation part. The first run had 17,849 examples and took about an hour on an H100. I used LoRA so I could train a small set of additional weights and merge them back into the model. When I went through the teacher replies I found boxes with the wrong machine specs or an uptime the machine couldn't possibly have.

Of the three small models I tried on the cleaned-up SSH data, Qwen3-0.6B did the best. The quantized file was about 391 MB. I used Qwen again for the sixth revision (r6), which is the one I ended up deploying. [r6 weights](https://huggingface.co/jrendek/threatgg-decoy-0.6b/tree/r6)

## From a session transcript to train.jsonl

Each run has a directory with a `run.env` for the protocols, base model and synthetic query inputs. The pipeline records completed steps and file checksums there too. I ran the first three steps from the project checkout.

```sh
run="$HOME/dev/distill-artifacts/runs/r6"
scripts/distill/pipeline.sh export "$run"
scripts/distill/pipeline.sh synth "$run"
scripts/distill/pipeline.sh prep "$run"
```

The export keeps the machine profile and previous turns in the prompt and the teacher's reply in the completion. I had 238,591 SSH rows to choose from. I removed duplicates and kept at most 24 examples per command pattern. There's only so much I want the model to learn from one scanner running the same command all afternoon.

Some database clients give me only half a second to answer. When one times out on its first statement I have the query it sent but no reply to train on. I gave `synth` a file of common first statements for each database and had the teacher answer them offline using the decoy profiles. After filtering I got another 104 SQL Server examples and 377 PostgreSQL examples that way.

The Go evaluator runs on each source separately during `prep`. On SSH it strips shell prompts the teacher left at the end of replies and drops SCP protocol exchanges. Of 19,355 SSH training rows, 17,064 made it through cleanup and 16,436 through the quality filter. With all four protocols combined I had 21,669 rows in `data/train.jsonl` and 2,372 in `data/holdout.jsonl`.

After the length check and validation split, I had 21,051 examples to train on. SSH accounted for 16,098 of them. SQL Server had the fewest. Of its 890 examples, 249 came through the session export and 641 came from generating replies offline.

[![Of 21,051 fitting examples, 16,098 were SSH, 2,709 PostgreSQL, 1,354 Telnet and 890 SQL Server. Of the SQL examples, 751 PostgreSQL and 641 SQL Server examples were generated offline.](r6-training-sources.png)](r6-training-sources.png)

## The command that trained r6

I copied the prepared data to a Runpod L40S. On the pod, the `train` stage ran this command. [Training code](https://github.com/joshrendek/threatgg-decoy)

```sh
cd /workspace
python cuda/train.py --data data --out out/qwen3-0.6b --model Qwen/Qwen3-0.6B
```

### Following one row through `train.py`

Take a six-CPU machine from the SSH session export. The `prompt` has the machine profile, three earlier exchanges and a final `nproc`. The entire `completion` is this assistant reply.

```json
{"stdout":"6\n","exit_code":0,"cwd":"/root"}
```

In `scripts/distill/cuda/train.py`, `main()` loads `train.jsonl` and calls `tok.apply_chat_template` on `prompt + completion`. Count the tokens *after* applying the template so you include the role markers. I dropped all 149 examples over 4,096 tokens out of the 21,669 I started with. If you truncate at the limit you can cut the closing brace off the reply you're teaching the model to send. The median example I actually trained on was 987 tokens. Only 1,260 went over 2,048.

I use `is_valid()` to keep a command template on the same side of the training/validation split.

```python
h = hashlib.sha256(("mlx-valid\x00" + template).encode()).digest()
return int.from_bytes(h[:2], "big") % 100 < pct
```

With `pct=2`, buckets 0 and 1 go to validation. `nproc` hashes to bucket 70. A four-CPU box and a six-CPU box can have different answers and both examples still go into training. After the split I only need the `prompt` and `completion` columns. That left 21,051 rows for training and 469 for validation (the 2,372 holdout prompts are in a separate file that `train.py` never reads).

Once I've split the rows, I pass the two datasets to TRL's `SFTTrainer`.

```python
trainer = SFTTrainer(
    model=model, args=cfg, train_dataset=train,
    eval_dataset=valid if len(valid) else None,
    processing_class=tok, peft_config=lora,
)
trainer.train()
```

With `completion_only_loss=True` the model sees the whole conversation up to and including `nproc`. The trainer masks out the prompt, including the earlier replies. It scores the completion one token at a time. Predicting the `6` in stdout counts. So does predicting the zero exit code, `/root` and the punctuation that makes this valid JSON. The `nproc` the visitor typed contributes context but no loss.

I loaded the Qwen weights in BF16 and left them frozen. `LoraConfig` adds rank-32 adapters to the linear layers (alpha 64, 5% dropout). I grouped examples by length to save on padding and used four examples per batch. After four batches the optimizer updates the adapter weights. I warmed up the learning rate to `2e-4`, used cosine decay and ran validation every 200 optimizer steps. Two epochs on the L40S took 5,732 seconds (about 96 minutes).

[![Training loss logged every 20 optimizer steps and validation loss at 14 checkpoints during r6 training. Validation loss fell from 0.246 at step 200 to 0.120 at step 2,632.](r6-loss-by-step.png)](r6-loss-by-step.png)

At step 200 the validation loss was 0.246. By step 1,400 it was down to 0.128. The remaining 1,232 updates got it to 0.120. That told me the adapter was getting better at predicting the tokens in held-out replies. To find out whether it could keep a SQL table straight across two queries, I had to run the model.

## Testing the file I was going to serve

At the end of `train.py` I save a copy of the adapter, then merge the weights and save the tokenizer alongside them.

```python
trainer.save_model(os.path.join(a.out, "adapter"))

merged = trainer.model.merge_and_unload()
merged.save_pretrained(os.path.join(a.out, "merged"))
tok.save_pretrained(os.path.join(a.out, "merged"))
```

The rest of the job runs from `/workspace`. It uses `merged` for both the reference replies and the 4-bit build.

```sh
python cuda/generate.py --model out/qwen3-0.6b/merged \
  --prompts prompts.jsonl --out replies-qwen3-0.6b.jsonl

python /root/llama.cpp/convert_hf_to_gguf.py out/qwen3-0.6b/merged \
  --outtype f16 --outfile gguf/qwen3-0.6b-f16.gguf
/root/llama.cpp/build/bin/llama-quantize \
  gguf/qwen3-0.6b-f16.gguf gguf/qwen3-0.6b-q4_k_m.gguf Q4_K_M
python remote/grammar_check.py qwen3-0.6b
```

I generated a BF16 reply for every holdout prompt with greedy decoding and thinking disabled. For the last check I ran the first 40 prompts through llama.cpp with the 4-bit file and the same grammar I use for serving. I got this in the log.

```text
qwen3-0.6b: Q4_K_M with grammar valid 39/40, identical to bf16 27/40
```

The one invalid reply kept printing blank lines. On a live SSH request the Go client reads stdout and the exit code out of that JSON. For the six-CPU example the visitor should see a line containing just `6`. For the SQL tests I went through the production student client and checked the rows I got back. On SQL Server, r6 got 29 of 30 opener cases right (r5 got 27). For PostgreSQL queries with a row limit it got 31 of 32 (also 27 on r5).

About 15 hours into the rollout I had 205 rejected PostgreSQL replies. 201 of them were for the same role-count query. If I ran it early in a replay I'd get one value back. If I ran it after a wider table result I'd sometimes get two values in a one-column row. Having the previous query in the transcript gave me a way to reproduce it. It also gave me a multi-turn SQL case for the next training set.

## How did it do against the hosted models?

I built HoneyBench so I could run the same traffic against my model, the teacher and a few hosted models. Checking the text against the teacher's reply only gets you so far. Two shells can word an error differently. I care whether the hostname agrees with the decoy profile and whether a table the client just created is still there when it queries it.

HoneyBench v2 has 536 individual turns and 100 whole sessions. In v1 I picked turns the teacher had answered cleanly, which left out some of the cases I cared about (like a database client timing out). In v2 those live requests can get picked too. For a single turn I give each model the recorded history. For a session it has to live with whatever it said on the previous turn.

### How HoneyBench scores a reply

`honeybench run` saves the replies so I can run `honeybench score` offline. In scorer v3, `Score` in `internal/ai/bench/score.go` checks the benchmark hash, item IDs and turn numbers. Pass the training file with `-train` and it skips turns with a template the model trained on (nine headline turns for r6). A timeout or missing reply on any of the remaining turns counts as a failure.

For a reply, `Score` passes the messages, profile and output to `eval.ScoreChat`. It gets the command or query from the last user message. Take the six-CPU machine again. If the reply to `nproc` parses fine but stdout says 8, `verifyCPUCount` in `internal/ai/eval/facts.go` fails the `facts.cpus` check. Unrelated checks are marked inapplicable. HoneyBench saves the name of each hard check that failed.

```go
for _, c := range r.HardFailures() {
    out.Failed = append(out.Failed, c.Name)
}
out.Pass = len(out.Failed) == 0
```

For SQL, `ScoreChat` parses the result set and checks the columns and how many rows the query could return. The scorer also records text similarity when it has a teacher reply. That's a separate column, so different wording won't fail a turn by itself.

A session has to pass every scored turn as well as the checks across turns. I skip inputs the service handles locally and rebuild the history with the model's own replies. `eval.ScoreSession` then checks them against each other. One PostgreSQL client sent r6 the same `SELECT` four times in a row and got 48 rows, then 16, 16 and 16. All four passed on their own. The session failed one check, `consistency.repeat`.

### Where the 93.2% comes from

With the production client, r6 passed 335/346 SSH turns, 79/79 Telnet, 79/80 PostgreSQL and 17/22 SQL Server. If you count them all together that's 510/527 (96.8%). I didn't want 346 SSH commands to drown out 22 SQL Server queries, so `TrackScore.fill` averages the four pass rates. That gives r6 93.2%. For sessions I just counted how many of the 100 passed all the way through.

| Model | Turn score | Sessions passed / 100 |
| --- | ---: | ---: |
| r6, production client | 93.2% | 88 |
| r6, bare model | 92.9% | 81 |
| Claude Haiku 5.5 | 82.5% | 75 |
| GLM 5.3 Flash | 80.6% | 64 |
| GPT-6 Luna | 80.0% | 75 |
| Qwen3.8-27B | 79.8% | 64 |
| DeepSeek V4 Flash | 78.7% | 75 |
| DeepSeek V4.1 Flash (1017) | 78.3% | 66 |
| Qwen3.8 Flash | 77.5% | 69 |
| Nemotron 3.5 Lightning | 73.0% | 59 |
| Claude Sonnet 5.5 | 12.1% | 2 |

I sent the hosted models the JSON schema through OpenRouter. Sonnet came back empty with no token usage on 1,196 of 1,550 replies across the run. HoneyBench counts those as provider refusals, which explains a lot of that row.

[![Whole sessions passed by r6 and nine hosted models, broken out by SSH, Telnet, PostgreSQL and SQL Server. Each cell gives the count and the number tested.](honeybench-sessions-by-protocol.png)](honeybench-sessions-by-protocol.png)

Haiku, GPT-6 Luna and DeepSeek V4 Flash each passed 75 sessions. If I were picking one for a SQL Server honeypot, I'd want to know that Haiku got 8/10 there, DeepSeek got 4/10 and Luna got 0/10. On PostgreSQL, Luna got 16/20, one more than r6. There are only ten SQL Server sessions in this set, so one reply can move that column quite a bit.

To compare revisions I use `paired()` in `report.go` to match turns by ID. r6 fixed nine turns that r5 failed and broke three that used to pass. The exact McNemar test uses those twelve disagreements. I got `p = 0.146` (the report needs p below 0.05 to call one better).

Both r6 runs used the same weights and llama.cpp grammar. I matched the sessions by ID to see what took the score from 81 to 88.

[![Outcomes for 100 matched r6 sessions. Both runs passed 80 and failed 11. Only the production client passed eight. Only the bare model passed one.](r6-production-client-pairs.png)](r6-production-client-pairs.png)

All eight sessions the client picked up were SSH. The one it lost was PostgreSQL. The Go client can stop a loop or salvage a partial reply. I tested those behaviors together, so I can count which sessions changed without guessing which bit of Go deserves the credit.

To rerun the r6 score, run this from the benchmark directory with the v3 scorer. You'll see 80.2% for sessions in the CLI. That's the average across the four protocols. If you count individual sessions in the results file you get 88 passes.

```sh
honeybench score -bench honeybench-v2 \
  -predictions results-v2/r6.served.predictions.jsonl \
  -train ../runs/r6/data/train.jsonl -out /tmp/r6-score.json
```

### Did the shell command succeed?

For the confusion matrix I used the 350 SSH and Telnet turns with a recorded teacher exit code. The teacher returned zero on 238 and nonzero on 112. This lets me compare which commands each model said succeeded. To settle a disagreement I'd still need to run the command on a real shell. The 93.2% turn score above uses the hard checks.

[![Shell exit-code confusion matrix for both r6 runs and all nine hosted models. Each row splits the same 238 reference successes and 112 reference failures by the model’s returned status. All counts are in the linked CSV.](honeybench-shell-exit-matrix.png)](honeybench-shell-exit-matrix.png)

DeepSeek V4 Flash and Haiku both passed 75 sessions. On the 112 commands where the teacher returned failure, DeepSeek returned success 50 times and Haiku did it 17 times. Go the other way and Haiku returned failure on 83 commands the teacher said succeeded. DeepSeek did that 16 times. I kept replies without a readable integer exit code in the counts under “No status”.

You can download the counts, turn-score intervals and session totals for the earlier models and client changes too. [CSV for all 24 saved runs](honeybench-v2-results.csv)

### Trying Bolt and Aion on HoneyBench Lite

In December I tried NVIDIA Bolt and Microsoft Aion on HoneyBench Lite. Lite has 30 sessions and 285 individual turns. I left out the same nine turns for all three models because their templates appeared in the r6 training data. That left 276 turns to score. I used the saved r6 production-client replies from my M1 Max and ran Bolt and Aion on a Vast A4000. Qwen4 ran out of VRAM before it answered its first case, so it has no score.

| Lite cases passed | r6 | Bolt | Aion |
| --- | ---: | ---: | ---: |
| Individual turns | 270/276 | 252/276 | 209/276 |
| SSH sessions | 7/7 | 6/7 | 1/7 |
| Telnet sessions | 7/7 | 7/7 | 7/7 |
| PostgreSQL sessions | 5/8 | 0/8 | 0/8 |
| SQL Server sessions | 5/8 | 0/8 | 0/8 |
| All sessions | 24/30 | 13/30 | 8/30 |

If I were still running just SSH Pot, Bolt's 6/7 would be close enough to r6's 7/7 for me to try it on more SSH sessions. It got all seven Telnet sessions through too. Then I looked at PostgreSQL. Bolt passed 46 of 54 queries given the recorded history. When it had to answer a whole session using its own replies, it failed all eight.

I need the same model to answer for the databases on threat.gg. Across PostgreSQL and SQL Server, Bolt and Aion each went 0/16. The r6 client I already run got through 10 of those same 16 sessions. I'd keep r6 on that evidence.

## What I tried after r6

r10 passed 88 of the 100 sessions. If I kept the r10 client and put the older r9 weights behind it I got 92. Recovering complete rows from a partial SQL reply helped in Go. I still wanted to be able to copy the model to another machine and get the same answers.

## Debugging the r11 training batches {#what-was-in-a-training-batch}

One of my r11 runs stopped after 3,200 minibatches. I had plenty of long replies in the training file, but when I counted the batches the trainer had read it had only gone through about 9% of the material. It had barely touched the long answers I was trying to get it to finish.

On the Mac I also found an off-by-one in the loss mask. The trainer pads rows to fit them in a batch. My checker used unpadded examples, so it missed the extra token getting scored at the end of every row. Padding was token zero, which decodes to an exclamation mark.

![Two loss masks over the same training row. Both score the answer, end-of-sequence token and newline. The original also scores the first padding token, which decodes to an exclamation mark.](loss-mask.png)

To test the fix I changed the contents of the padding and ran the same batch twice. Once I fixed the end index I got identical loss and gradients both times. That gives me a regression test I can run without waiting to see what the model prints.

For the 0.6B retry I used MLX on the Mac. Both runs started from the same merged r9 model. Each seed got its own training data and a fresh adapter directory. This is the command for seed 11 (I've shortened the local paths, including the one to Python).

```sh
artifacts="$HOME/dev/distill-artifacts"
run="$artifacts/runs/r11-stopping"
python scripts/distill/lora.py -c "$run/repair-configs/seed-11.json" \
  --model "$artifacts/r9/out/qwen3-0.6b/merged" \
  --data "$artifacts/runs/r11-retention/repair-mlx/seed-11" \
  --adapter-path "$run/repair-out/seed-11"
```

For seed 29 I changed the config, data and output paths. Both configs use a batch size of one and accumulate gradients over 174 examples per update. At 34,626 iterations that's 199 weight updates, which is the number I used to label the checkpoint. On the benchmark I was using then, the exported models passed 94 and 95 of 100 sessions. Both still missed the SSH target and produced too many malformed replies for the tighter check. I kept the checkpoints.

## Was another training run worth it? {#was-i-being-too-picky}

I also tried Qwen at 1.7 billion parameters. For one run (Q44 in my notes) I had results for the exact same 100 sessions before and after training, so I could look up which ones changed.

![Of 100 matched sessions, 75 passed both checkpoints and 20 failed both. Two went from fail to pass after training and three went from pass to fail.](matched-sessions.png)

The starting checkpoint passed 78 sessions. The trained model passed 77, with PostgreSQL accounting for 14 of the 23 failures. I found a timestamp in a separate SQL check where the column type was right but our Go parser couldn't read the value. I edited just the timestamp text in the saved replies and all eight parser rejections went away.

Before paying for another GPU I counted how far fixing the format could get me. Nine sessions failed on reply format alone. Even if I fixed every one I'd go from 77 to 86 passes. I needed 92. One more session had a format error *and* the wrong rows, so fixing the format wouldn't help it pass. I'd spent over $200 on Runpod by then. I kept r6 in production and stopped paying for training runs.

## What the A4000 could serve

I tried the r6 Q4_K_M file on a Runpod A4000. At $0.174 an hour including disk I could leave it up for a 31-day month for about $129. With up to 12 requests in flight, only 8 of 36 ordinary requests finished within their three-second deadline.

Turning off llama.cpp's extra RAM prompt cache helped the most. I kept the pooled HTTPS connections, the same weights and the same 12 slots. With the cache set to zero instead of 2 GiB, 28 of 36 requests finished in time. I also tried FP16 for the attention key/value cache, then replayed the same six SQL openers at different levels of concurrency.

[![A4000 SQL opener trial. r6 answered 10 of 12 within the deadline one at a time, zero of 12 three at a time, and zero of 18 six at a time.](a4000-sql-deadline.png)](a4000-sql-deadline.png)

The first query gets 500 ms, and the client gives the student 400 ms of that. Sending one at a time, I got 10 of 12 back from r6. Those ten took a median of 376 ms end to end. As soon as I sent three at once, r6 missed every opener in the test. A fallback reply doesn't count as a hit here.

I pointed production at the A4000 for a short trial on November 25. In the first five minutes or so it served 128 of 134 attempts. Median time for a reply it served was 614 ms, mostly SSH. I didn't get a single PostgreSQL reply in that sample. I still want to see what happens when there's some database traffic.

I've still got r6 and both 199-update checkpoints on disk. Before I run them again I want to check which test examples or templates got into each training set. If there's enough left to run all three on sessions they haven't seen, I can compare them without another training run.
