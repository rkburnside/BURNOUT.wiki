1. the pulses are being received every 21580us. this is because I set the pulse in time-out to 20000us. since a standard servo duty cycle is 20000us, this causes the pro-mini to miss ~10% of the pulses. this is just fine. the switching functions work just fine and react correctly. i am not concerned with it missing 10% of the pulses.
2. the pro-mini will NOT set a state now until the signal is stable.
3. if the rx and tx are on, the rx outputs the tx signal.
4. if the rx and tx are on, then the tx is offed, the rx will continue to output the last signal from the tx.
5. if the tx is off and then the rx turned on, it will output 0 for a signal length.