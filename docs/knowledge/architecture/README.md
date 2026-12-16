# Architecture

The [policy](../../../agent/networks.py) splits node inputs into oscillator state and desired phase encoding. The [coupling layer](../../../agent/actor_net.py) aggregates neighbor information to compute the features used for the control action.
