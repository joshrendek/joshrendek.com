---
title: "Repurposing Qwen for my honeypots"
url: /2026/11/training-a-small-model-for-my-honeypots/
date: 2026-11-25T16:00:00-05:00
categories: [machine-learning]
description: "What the SSH and database sessions on threat.gg tell me about scanners, and what happened when I trained a small model to keep those conversations going."
draft: true
---

In July 2014, a lot of the SSH traffic to my honeypot, SSH Pot, came from clients that ran one command.

```sh
ssh user@host 'uname'
```

My Go handler compared the request payload to `uname`. Both strings printed as `uname` in my log. The payload had four extra bytes at the front for the length. Once I skipped those bytes, the agent sent back `Linux` and closed the channel. [SSH Pot](https://github.com/joshrendek/sshpot-com) · [My post with the Go code](/2014/07/go-lang-compare-star-ssh-dot-request-dot-type-against-a-string/)

That worked for commands I knew about. What I wanted to see was the next command in an interactive shell. If someone types a command I never wrote a handler for and gets a believable answer, what do they type next? That question is why I wanted model replies for threat.gg, my project for running honeypots on your own servers.

My early notes mention Splunk’s DECEIVE, an SSH honeypot that uses a language model to answer commands. Sai Kiran Reddy Junnuthula and Vibhutesh Kumar Singh tried several models with it. They gave `ls` a made-up flag and got an apology. I expect `ls` to tell me which option it did not recognize. [Splunk’s DECEIVE write-up](https://www.splunk.com/en_us/blog/security/deceive-ai-honeypot-concept.html) · [Junnuthula and Singh’s paper](https://doi.org/10.1109/SMART66937.2025.11389636)

## What the honeypots record {#what-i-get-out-of-answering}

When I open an SSH session in threat.gg, I can see what the visitor typed and which directory they were in. Next to the command I see the decoy’s reply and exit code. For PostgreSQL I can look up the query, the rows we sent back and the database profile we used. In one two-hour window, I matched all 10,918 records of generated replies to the queries that prompted them.

Before I trained a model, I saw scanners run `nproc` and `lscpu` to check the CPU. Then they ran a pipeline that picked the GPU product name out of `nvidia-smi -q`. The visitor asked which card was in the box. Our decoy supplied the NVIDIA card in the answer.

Over two months that summer I counted 54,613 GPU checks across 24,038 SSH sessions. Even when the IP changed, I found sessions with the same command sequence and SSH client banner. The commands told me someone was looking for GPUs. They gave me no way to tell mining from inference. [Summer SSH campaign report](https://threat.gg/blog/ssh-threat-actors-may-july-2026)

I wondered if the hardware we advertised explained why some bots stayed to download something. In October I compared 623 sessions that issued a download command with about 48,700 that stopped. Both groups saw much the same mix of CPU and graphics replies. The hardware replies did not explain why one group stayed.

Once I have a file, I can find it again by its SHA-256 hash, even under a different name. I went back through the records and found over 120,000 links between shell commands and downloaded files. Those links pointed to only 2,201 distinct samples.

## Why train a model this small?

By October I had seen nearly 40,000 distinct command patterns. I can answer `nproc` in a few lines of Go. For commands I missed, I wanted one model for SSH, Telnet, PostgreSQL and SQL Server. Its replies had to match the machine specs in my Go handlers.

A hosted model needs the session history, and the client has to wait for another round trip. Our service only tries the larger model if it has at least 1.5 seconds left. A database client can give me just half a second for its first query.

I started with SSH because I already had the commands and the larger model’s replies. I used that model as the teacher and trained a smaller model to answer the same commands. That is what I mean by distillation. Some teacher replies gave the wrong machine specs or claimed an uptime the machine never reached.

My first run used 17,849 examples and took about an hour on an H100. I used LoRA to train a small set of extra weights, called an adapter. After training I merged those weights into the model.

Of the three small models I tried on the cleaned-up SSH data, Qwen3-0.6B did the best. After quantization, which stores the weights with fewer bits, the file was about 391 MB. I used Qwen again for the sixth revision, r6. That is the version I deployed. [r6 weights](https://huggingface.co/jrendek/threatgg-decoy-0.6b/tree/r6)

## From a session transcript to train.jsonl

Each run has a directory with a `run.env` for the protocols, base model and synthetic query inputs. The pipeline records completed steps and file checksums there too. I ran the first three steps from the project checkout.

```sh
run="$HOME/dev/distill-artifacts/runs/r6"
scripts/distill/pipeline.sh export "$run"
scripts/distill/pipeline.sh synth "$run"
scripts/distill/pipeline.sh prep "$run"
```

The export splits an example in two. The prompt contains the machine profile and the earlier commands and replies. The completion is the reply I want the model to learn. I had 238,591 SSH rows to choose from. I removed duplicates and kept at most 24 examples per command pattern. One scanner running the same command all afternoon supplied plenty of examples on its own.

When a database client times out on its first query, I have the query but no reply for training. For each database, I gave `synth` a file of common first queries. I had the teacher answer them offline using the decoy profiles. After filtering, that gave me another 104 SQL Server examples and 377 PostgreSQL examples.

The Go evaluator runs on each source separately during `prep`. On SSH it strips shell prompts the teacher left at the end of replies and drops SCP protocol exchanges. Of 19,355 SSH training rows, 17,064 made it through cleanup and 16,436 through the quality filter. With all four protocols combined I had 21,669 rows in `data/train.jsonl` and 2,372 in `data/holdout.jsonl`.

After removing long examples and setting some aside for validation, I had 21,051 examples for training. SSH accounted for 16,098. SQL Server had the fewest examples, with 249 from recorded sessions and 641 from replies I generated offline. That gave me 890 in all.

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

In `scripts/distill/cuda/train.py`, `main()` loads `train.jsonl` and calls `tok.apply_chat_template` on `prompt + completion`. The template adds markers that tell the model who said what. I count tokens, the pieces of text the model reads, after that step so the markers count too.

Of my 21,669 examples, 149 exceeded the 4,096-token limit. I dropped those examples. Cutting a reply at the limit can cut off the closing brace in the JSON. The median example I trained on was 987 tokens. Only 1,260 went over 2,048.

I use `is_valid()` to split the examples by command template. This keeps every example of the same template together.

```python
h = hashlib.sha256(("mlx-valid\x00" + template).encode()).digest()
return int.from_bytes(h[:2], "big") % 100 < pct
```

With `pct=2`, buckets 0 and 1 go to validation. `nproc` hashes to bucket 70. A four-CPU box and a six-CPU box give different answers to that command, but both examples go into training. I keep just the `prompt` and `completion` columns. That leaves 21,051 training rows and 469 validation rows.

The 2,372 holdout prompts live in a separate file for later tests. `train.py` never reads it.

I pass the training and validation rows to TRL’s `SFTTrainer`.

```python
trainer = SFTTrainer(
    model=model, args=cfg, train_dataset=train,
    eval_dataset=valid if len(valid) else None,
    processing_class=tok, peft_config=lora,
)
trainer.train()
```

With `completion_only_loss=True`, the model reads the whole prompt, including the earlier replies and the visitor’s final `nproc`. Only predictions for the completion count toward training loss. Loss measures how well the model predicts each next token. The `6` in stdout counts. So do the zero exit code, `/root` and the punctuation around them. The visitor’s command gives the model context and contributes no loss.

I loaded the Qwen weights in BF16, a 16-bit number format, and kept those weights fixed. `LoraConfig` adds rank-32 adapters to the linear layers (alpha 64, 5% dropout). I grouped examples of similar length together so they needed less padding. I used four examples per batch and updated the adapter weights after every four batches.

I raised the learning rate to `2e-4`, then lowered it along a cosine curve. I ran validation every 200 optimizer steps. Two passes through the training data on the L40S took 5,732 seconds (about 96 minutes).

[![Training loss logged every 20 optimizer steps and validation loss at 14 checkpoints during r6 training. Validation loss fell from 0.246 at step 200 to 0.120 at step 2,632.](r6-loss-by-step.png)](r6-loss-by-step.png)

At step 200 the validation loss was 0.246. By step 1,400 it fell to 0.128. The last 1,232 updates brought it down to 0.120. The adapter got better at predicting replies I set aside for validation. I still wanted to know if it got the rows right when a client queried the same SQL table twice.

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

For every holdout prompt I generated a reference reply with the BF16 model. I turned thinking off and used greedy decoding, which picks the most likely token at each step. Then I ran the first 40 prompts through llama.cpp with the 4-bit file. I used the same grammar that limits the reply format in production. Here is what turned up in the log.

```text
qwen3-0.6b: Q4_K_M with grammar valid 39/40, identical to bf16 27/40
```

The one invalid reply kept printing blank lines. For SSH the Go client reads stdout and the exit code from the JSON. On our six-CPU machine, the visitor gets a line with just `6` when the model answers correctly.

For SQL I sent the queries through the client that calls the small model in production. I checked the rows it returned. On SQL Server, r6 got 29 of 30 first queries right, up from 27 on r5. On PostgreSQL queries with a row limit, r6 got 31 of 32, also up from 27.

About 15 hours into the rollout, the client had rejected 205 PostgreSQL replies. Of those, 201 answered the same query to count roles. Early in a replay I got one value. After a query that returned more columns, I sometimes got two values in a one-column row. I used the earlier query in the transcript to reproduce the error. I kept the sequence for the next training set.

## How did it do against the hosted models?

I built HoneyBench to replay the same traffic against my model, the teacher and several hosted models. Two shells can word an error differently and both get it right. What I want to know is whether the hostname matches the decoy profile. If a client creates a table, can it still query that table on the next turn?

HoneyBench v2 has 536 individual turns and 100 whole sessions. In v1 I picked turns the teacher answered cleanly. That left out requests from clients that timed out. In v2 I can include those requests too. For an individual turn, each model gets the same recorded history. For a whole session, each model gets its own earlier replies.

### How HoneyBench scores a reply

`honeybench run` saves the replies so I can run `honeybench score` offline. In scorer v3, `Score` in `internal/ai/bench/score.go` checks the benchmark hash, item IDs and turn numbers. If I pass the training file with `-train`, the scorer skips turns whose templates appear in that file. For r6 that excludes nine turns from the overall score. A timeout or missing reply on any remaining turn counts as a failure.

`Score` passes the messages, machine profile and reply to `eval.ScoreChat`. It reads the command or query from the last user message. Take the six-CPU machine again. Suppose the reply to `nproc` is valid JSON but stdout says 8. The function `verifyCPUCount` in `internal/ai/eval/facts.go` flags the failure under `facts.cpus`. HoneyBench skips unrelated checks and records the name of each hard check that fails. Any one of those failures costs the turn.

```go
for _, c := range r.HardFailures() {
    out.Failed = append(out.Failed, c.Name)
}
out.Pass = len(out.Failed) == 0
```

For SQL, `ScoreChat` reads the result, checks the columns and checks how many rows the query allows. When I have a teacher reply, the scorer also records how closely the text matches. Different wording alone never fails a turn.

For a session, HoneyBench skips inputs the service handles locally. It builds the history from the model’s own replies. Every scored turn has to pass. Then `eval.ScoreSession` checks whether the replies agree with each other.

One PostgreSQL client sent r6 the same `SELECT` four times. It got 48 rows the first time, then 16, 16 and 16. Each reply passed on its own. The counts changed for the same query, so the whole session failed `consistency.repeat`.

### Where the 93.2% comes from

With the production client, r6 passed 335/346 SSH turns, 79/79 Telnet, 79/80 PostgreSQL and 17/22 SQL Server. Count all the turns together and you get 510/527 (96.8%). I wanted those 22 SQL Server queries to count as much as the 346 SSH commands. So `TrackScore.fill` averages the four protocol pass rates. That gives r6 93.2%. For sessions I counted how many of the 100 passed from start to finish.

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

I sent the hosted models the JSON schema through OpenRouter. On 1,196 of 1,550 replies, Sonnet returned empty text and reported no token usage. HoneyBench counted those replies as provider refusals.

[![Whole sessions passed by r6 and nine hosted models, broken out by SSH, Telnet, PostgreSQL and SQL Server. Each cell gives the count and the number tested.](honeybench-sessions-by-protocol.png)](honeybench-sessions-by-protocol.png)

Haiku, GPT-6 Luna and DeepSeek V4 Flash each passed 75 sessions. Look at SQL Server alone and Haiku passed 8/10, DeepSeek passed 4/10 and Luna passed 0/10. On PostgreSQL, Luna passed 16/20, one more than r6. With only ten SQL Server sessions, one session moves the pass rate by ten percentage points.

To compare revisions, I use `paired()` in `report.go` to match turns by ID. r6 fixed nine turns that r5 failed and broke three that used to pass. The exact McNemar test uses those twelve disagreements to compare the revisions. I got `p = 0.146`. The report needs a value below 0.05 to call one better.

Both r6 runs used the same weights and llama.cpp grammar. I matched the sessions by ID to see what took the score from 81 to 88.

[![Outcomes for 100 matched r6 sessions. Both runs passed 80 and failed 11. Only the production client passed eight. Only the bare model passed one.](r6-production-client-pairs.png)](r6-production-client-pairs.png)

All eight sessions the client picked up were SSH. The one it lost was PostgreSQL. The Go client can stop a loop or recover part of a reply. I tested both changes together. I can tell which sessions changed, but I cannot tell which bit of Go made the difference.

From the benchmark directory, run this command with the v3 scorer. It prints 80.2% for sessions because it averages the four protocol pass rates. Count the sessions in the results file and you get 88 passes.

```sh
honeybench score -bench honeybench-v2 \
  -predictions results-v2/r6.served.predictions.jsonl \
  -train ../runs/r6/data/train.jsonl -out /tmp/r6-score.json
```

### Did the shell command succeed?

For the confusion matrix, I used the 350 SSH and Telnet turns where I had the teacher’s exit code. Zero means the command succeeded. The teacher reported success on 238 turns and failure on 112. The matrix shows where each model agreed with the teacher. To settle a disagreement, I still need to run the command on a real shell. HoneyBench uses the hard checks for the 93.2% turn score.

[![Shell exit-code confusion matrix for both r6 runs and all nine hosted models. Each row splits the same 238 reference successes and 112 reference failures by the model’s returned status. All counts are in the linked CSV.](honeybench-shell-exit-matrix.png)](honeybench-shell-exit-matrix.png)

On the 112 commands where the teacher reported failure, DeepSeek V4 Flash reported success 50 times. Haiku did that 17 times. In the other direction, Haiku reported failure on 83 commands the teacher said succeeded. DeepSeek did that 16 times. I counted replies without a readable integer exit code under “No status”.

You can download the counts, turn-score intervals and session totals for the earlier models and client changes too. [CSV for all 24 saved runs](honeybench-v2-results.csv)

### Trying Bolt and Aion on HoneyBench Lite

In December I tried NVIDIA Bolt and Microsoft Aion on HoneyBench Lite. Lite has 30 sessions and 285 individual turns. Nine turns used templates from the r6 training data, so I left those nine out for all three models. That left 276 individual turns.

I used the saved replies from the r6 production client on my M1 Max. I ran Bolt and Aion on a Vast A4000. Qwen4 ran out of GPU memory before it answered its first case, so it has no score.

| Lite cases passed | r6 | Bolt | Aion |
| --- | ---: | ---: | ---: |
| Individual turns | 270/276 | 252/276 | 209/276 |
| SSH sessions | 7/7 | 6/7 | 1/7 |
| Telnet sessions | 7/7 | 7/7 | 7/7 |
| PostgreSQL sessions | 5/8 | 0/8 | 0/8 |
| SQL Server sessions | 5/8 | 0/8 | 0/8 |
| All sessions | 24/30 | 13/30 | 8/30 |

On SSH, Bolt finished 6/7 sessions to r6’s 7/7. It also passed all seven Telnet sessions. For SSH Pot alone, I see enough there to try Bolt on more SSH traffic.

Then I looked at PostgreSQL. With the recorded history, Bolt passed 46 of 54 individual queries. Across whole sessions it had to work with its own replies. It failed all eight PostgreSQL sessions and all eight SQL Server sessions.

I need one model for both shells and databases. Bolt and Aion each passed 0/16 database sessions. The r6 client I already run passed 10 of those same 16. That gives me a reason to keep r6 on threat.gg.

## What I tried after r6

r10 passed 88 of the 100 sessions. I kept the r10 client and swapped in the older r9 weights. That combination passed 92. The Go client helped by recovering complete rows from a partial SQL reply. I still wanted to copy the model to another machine and get the same answers there.

## Debugging the r11 training batches {#what-was-in-a-training-batch}

One of my r11 runs stopped after 3,200 minibatches. The file had plenty of long replies. When I counted what the trainer actually read, it came to about 9% of the material. It barely reached the long answers I wanted it to finish.

On the Mac I also found an off-by-one error in the loss mask, which selects the tokens that count during training. The trainer adds padding to make rows fit in a batch. My test used rows without padding, so it missed the extra token the trainer scored at the end of each row. The first padding token was zero. It decodes to an exclamation mark.

![Two loss masks over the same training row. Both score the answer, end-of-sequence token and newline. The original also scores the first padding token, which decodes to an exclamation mark.](loss-mask.png)

To test the fix, I changed the contents of the padding and ran the same batch twice. After I fixed the end index, both runs gave the same loss and gradients. Now I can test for that bug without waiting to see what the model prints.

For the 0.6B retry I used MLX on the Mac. Both runs started from the same merged r9 model. Each random seed had its own training data and adapter directory. Here is the command for seed 11, with shorter local paths, including the path to Python.

```sh
artifacts="$HOME/dev/distill-artifacts"
run="$artifacts/runs/r11-stopping"
python scripts/distill/lora.py -c "$run/repair-configs/seed-11.json" \
  --model "$artifacts/r9/out/qwen3-0.6b/merged" \
  --data "$artifacts/runs/r11-retention/repair-mlx/seed-11" \
  --adapter-path "$run/repair-out/seed-11"
```

For seed 29 I changed the configuration, data and output paths. Both runs used one example per batch and accumulated gradients over 174 examples before each weight update. At 34,626 iterations that gave me 199 updates. I used that number to label the saved model, or checkpoint.

On the benchmark I used then, the two models passed 94 and 95 of 100 sessions. Both missed my SSH target. Both produced too many malformed replies for the tighter check. I kept the checkpoints.

## Was another training run worth it? {#was-i-being-too-picky}

I also tried Qwen at 1.7 billion parameters. For one run, Q44 in my notes, I tested the same 100 sessions before and after training. I went back to see which sessions changed.

![Of 100 matched sessions, 75 passed both checkpoints and 20 failed both. Two went from fail to pass after training and three went from pass to fail.](matched-sessions.png)

The starting checkpoint passed 78 sessions. The trained model passed 77. PostgreSQL accounted for 14 of its 23 failures. In a separate SQL check I found a timestamp with the right column type and a value our Go parser rejected. I edited just the timestamp text in the saved replies. All eight parser rejections went away.

Before paying for another GPU, I counted the sessions that failed on reply format alone. There were nine. Fixing all nine gets me from 77 to 86 passes. I needed 92. One more session had a format error and the wrong rows. Fixing its format still leaves the rows wrong.

By then I had spent over $200 on Runpod. I kept r6 in production and stopped paying for training runs.

## What the A4000 could serve

I tried the r6 Q4_K_M file on a Runpod A4000. At $0.174 an hour including disk, a 31-day month came to about $129. With up to 12 requests in flight, only 8 of 36 ordinary requests finished within three seconds.

Turning off llama.cpp’s extra RAM cache for prompts helped the most. I kept the pooled HTTPS connections, the same weights and the same 12 slots. When I dropped the cache from 2 GiB to zero, 28 of 36 requests finished in time. Next I tried FP16 for the attention key/value cache. I replayed the same six first queries and varied how many I sent at once.

[![A4000 SQL opener trial. r6 answered 10 of 12 within the deadline one at a time, zero of 12 three at a time, and zero of 18 six at a time.](a4000-sql-deadline.png)](a4000-sql-deadline.png)

The first query gets 500 ms. My client gives the small model 400 ms of that. One query at a time, r6 answered 10 of 12 before the deadline. Those ten took a median of 376 ms end to end. At three queries at once, r6 missed every deadline. I only counted answers from the model. A fallback reply did not count.

On November 25 I pointed production at the A4000 for a short trial. In the first five minutes or so it served 128 of 134 attempts. Most of the traffic was SSH. The replies it served took a median of 614 ms. I saw no PostgreSQL replies in that sample. I still want to try it with live database traffic.

I still have r6 and both 199-update checkpoints on disk. Before I compare them, I want to see which test examples or templates appeared in each training set. If enough sessions are new to all three models, I can run that comparison without paying for another training run.
