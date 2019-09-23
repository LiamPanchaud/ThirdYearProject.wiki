Spiking neuron model based on a voltage and an adaptation current.

When a neuron fires;  
_V_ -> _V_<sub>r</sub> &nbsp;&nbsp;&nbsp;&nbsp; There is a voltage reset  
_w_ -> _w_ + _b_ &nbsp;&nbsp; The adaptation current evolves

## In Physiological Terms  

![capacitive-current](https://latex2png.com/pngs/6c21505c4ad090364cfecb115302b5d7.png)

This equation expresses conservation of currents across a membrane. Capacitive current _C dV/dt_ is balanced by membrane currents and an injected current _I_.  

* _component 1_ is a linear leak current which increases with distance from resting potential.  
* _component 2_ is an exponential term describing voltage dependent activation of the sodium channel (which assumes activation is instantaneous)  
* _component 3_ is the adaptation current _w_  
And, as mentioned, _I_ is the injected current.  
  
> NOTE: g<sub>L</sub> is a "leak conductance" relating to the conductance of a "leak channel", or [two-pore-domain potassium channel](https://en.wikipedia.org/wiki/Two-pore-domain_potassium_channel)

![adaptation-factor](https://latex2png.com/pngs/611e1ef5dd6c6086768b484721c53253.png)
  
This describes the evolution of the adaptation current with time constant _T_<sub>w</sub>. It includes spike-triggered changes via the reset _w_ -> _w_ + _b_, as well as linear coupling of the second variable with the voltage (via parameter _a_)  