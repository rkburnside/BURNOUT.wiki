The really weird bit is the placing of the "return" statements. When looking
at, say, "twi_readFrom()" I saw two while loops (line 129 and 153) where things
could be getting stuck and thought it would be easy to modify them to exit
after a timeout had elapsed. No such luck. The first while loop and following
code is as follows:

```
// wait until twi is ready, become master receiver
    while(TWI_READY != twi_state){
        continue;
    }

    twi_state = TWI_MRX;
    // reset error state (0xFF.. no error occured)
    twi_error = 0xFF;
```