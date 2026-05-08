The **pull-up resistor** is very common in digital circuits.  
It is simply a resistor connected from an input pin to **VCC** (the positive supply of the circuit).

<p align="center">
<img align="middle" width="400" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/pullup_res.jpg?raw=true">  
</p>

Pull-up resistors are used to ensure a **HIGH state** on the input pin when a button is **not pressed**.  
Without a pull-up, the input pin would **float**, and the signal could randomly switch between HIGH and LOW due to noise or interference.

`Luciferin` uses **GPIO0** as the default `INPUT_PULLUP` for the hardware button.
