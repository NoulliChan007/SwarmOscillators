# SwarmOscillators project map

The [project README](../README.md) covers installation, training, simulation and the SIES paper.

## 可编程同步

从[项目愿景](instructions/1-principles/project.md)和[研究笔记](notes/2026-12-16-programmable-synchronization/index.html)了解研究动机。查看[五项核心挑战](instructions/3-directions/research.md)与[研究计划](strategy/NoulliChan007.md)。

整理实验时，按[评估方法](knowledge/evaluation/README.md)核对[实验记录](experiments/README.md)，在[评估进度表](knowledge/what-to-optimize/README.md)查看各项结论与缺失证据。

## Documentation

| Directory | Contents |
| --- | --- |
| [instructions](instructions/) | Project principles, rules, research directions and preferences |
| [notes](notes/) | Discussions, proposals and open questions |
| [experiments](experiments/) | Results, evidence and reproduction steps for individual experiments |
| [knowledge](knowledge/) | Findings organized by topic and linked to their evidence |
| [skills](skills/) | Reusable procedures for recurring tasks |
| [strategy](strategy/) | Research priorities, trade-offs and decisions |
| [dev_log](dev_log/) | A daily record of work across experiments |

## Code and artifacts

| Task | Starting points |
| --- | --- |
| Train a coupling policy | [Training loop](../train.py), [TD3 agent](../agent/td3.py), [oscillator environment](../environment/env.py) |
| Inspect or test a trained policy | [Policy](../agent/networks.py), [coupling layer](../agent/actor_net.py), [checkpoints](../model_params/), [test script](../test_model.py) |
| Evaluate synchronization | [Experiment scripts](../experiments/), [phase metrics](../data_utils.py), [comparison models](../other_models/) |
| Generate robot gaits | [Centipede simulation](../simulation/), [hexapod experiments](../experiments/hexapod/) |
| Run node classification | [SIES-GNN entry point](../sies_gnn/run_GNN.py) |
