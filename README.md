# MiniCPM-o 5.5 A100 qualification artifacts

Bounded qualification evidence for `recipes/OpenBMB/MiniCPM-o-5_5-A100.md`.
This is not a throughput benchmark.

- Checkpoint: `openbmb/MiniCPM-o-5_5` at `360ce87c6f5b6d88a0744d1cf1c5e267f2ca91be`
- Runtime: vLLM 0.36.0, vLLM-Omni `515e397be`
- Hardware: 2x NVIDIA A100 80 GB
- Speech profile: `vllm_omni/deploy/minicpmo_5_5_audio.yaml`
- Placement: Thinker TP2 on GPU 0 and GPU 1, Talker on GPU 0, vocoder on GPU 1

## two-turn/

One `barge_in_client.py` speech session with the bundled voice. Both
`response.done` events have `status: completed`. The follow-up reply is
`Seven plus five equals twelve.` in `response_2_completed.wav` (mono 24 kHz,
3.28 s).

## timing-sessions/

Five two-turn speech sessions. `listen_stage_gen_time_ms.csv` lists every
Thinker listen unit `stage_gen_time_ms`. Warm samples exclude listen unit 1
of each session (58 warm units).

## memory/

`nvidia-smi` samples. `idle_mem.csv` is after speech startup.
`gpu_mem.csv` is the per-second series during the two-turn session.
`after_mem.csv` is the peak observed in that series.
