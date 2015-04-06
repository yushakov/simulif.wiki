
***
The simulation is supposed to be launched from the command line as following:

simulif.exe -t simulation_time -s points_to_skip [-n initial_state mu sigma reset_level spike_level threshold [-f cos Amplitude Omega InitialPhase] [-k weight neuron_number [-k ...]] [-n ... [-f ...] [-k ... [-k ...] ...] ...]

Where:
  _simulation_time_ &mdash; is obvious; just take into account the differential equation step size, which is 10^-4^;
  _points_to_skip_ &mdash; is the number of trajectory points to be skipped at the output; don't worry: all spikes go to the output;
  _reset_level_ &mdash; means the membrane potential level right after a spike;
  _spike_level_ &mdash; spike height for the output, just to draw it somehow;
  _threshold_ &mdash; is obviously a level for membrane potential, reaching which a neuron produces a spike;
  _cos_ &mdash; is a string parameter, written as "cos", going after "-f" switcher, meaning that the neuron should be a sensory neuron receiving harmonic input parameterized by _Amplitude_, circular frequency _Omega_, and an _InitialPhase_;
  "-k" switcher should be used to create a uni-directional connection from the current neuron (started from "-n") to another neuron in the network with the number _neuron_number_. Neurons are enumerated according to "-n" appearance and starting from zero.

This is the example of launching lines from a *.bat file:
@simulif.exe -t 4000 -s 1000 ^@
@-n 0.0 1.0    4.0 0.0 3.0 1.0 -f cos 1.084  0.4 0.0 ^@
@-n 0.0 1.0    4.0 0.0 3.0 1.0 -f cos 1.1393 0.53333333333333333333 0.0 ^@
@-n -1. 0.3665 4.0 -1. 3.0 1.0 ^@
@   -k 0.98 0 ^@
@   -k 0.98 1@