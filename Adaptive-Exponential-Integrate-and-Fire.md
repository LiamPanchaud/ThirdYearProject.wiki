Spiking neuron model based on a voltage and an [adaptation](Spike-Frequency-Adaptation) current.

When a neuron fires;  
_V_ -> _V_<sub>r</sub> &nbsp;&nbsp;&nbsp;&nbsp; There is a voltage reset  
_w_ -> _w_ + _b_ &nbsp;&nbsp; The adaptation current evolves

## In Physiological Terms  

![capacitive-current](https://i.imgur.com/dRms3Vl.png)

This equation expresses conservation of currents across a membrane. Capacitive current _C dV/dt_ is balanced by membrane currents and an injected current _I_.  

* _component 1_ is a linear leak current which increases with distance from resting potential.  
* _component 2_ is an exponential term describing voltage dependent activation of the sodium channel (which assumes activation is instantaneous)  
* _component 3_ is the adaptation current _w_  
And, as mentioned, _I_ is the injected current.  
  
> NOTE: g<sub>L</sub> is a "leak conductance" relating to the conductance of a "leak channel", or [two-pore-domain potassium channel](https://en.wikipedia.org/wiki/Two-pore-domain_potassium_channel)

![adaptation-factor](https://i.imgur.com/eAZyTsa.png)
  
This describes the evolution of the adaptation current with time constant _T_<sub>w</sub>. It includes spike-triggered changes via the reset _w_ -> _w_ + _b_, as well as linear coupling of the second variable with the voltage (via parameter _a_)   
  
#### Variables  

* *V* is membrane potential
* *w* is the adaptation variable
* *I* is the input (injected) current
* *C* is the membrane capacitance
* *g<sub>L</sub>* is the leak conductance
* *E<sub>L</sub>* is the leak reversal potential (research this)
* *V<sub>T</sub>* is the threshold 
* *Δ<sub>T</sub>* is the slope factor, related to the sodium activation curve. (Usually 2?)
* *a* is the adaptation coupling parameter (research this)
* *τ<sub>w</sub>* is the adaptation time constant
  
  
> [Source](http://www.scholarpedia.org/article/Adaptive_exponential_integrate-and-fire_model)