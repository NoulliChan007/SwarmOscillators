# SwarmOscillators project map

The [project README](../README.md) covers installation, training, simulation and the SIES paper.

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
