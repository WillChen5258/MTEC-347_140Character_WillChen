# MTEC-347_140Character_WillChen

## What I Did
I created a short generative SuperCollider patch that can produce a constant glitch texture. It's made of tiny square wave pulses that generate randomly at different speeds and pitches.

{var d,r,t,f;d=Impulse.kr(2);r=TRand.kr(2,50,d);t=Dust.kr(r);f=TRand.kr(100,8e3,t);Out.ar(0,(Pulse.ar(f)*Decay.kr(t,0.02)*10).dup(2))}.play;

## How I Did It

### var d,r,t,f;
This code declares the variables.

### d = Impulse.kr(2);
It generates a trigger 2 times per second.

### r = TRand.kr(2,50,d);
For every trigger, it will choose a random number between 2 and 50. It creates both silence and glitch bursts.

### t = Dust.kr(r);
It generates random impulses at rate r.

### f = TRand.kr(100,8e3,t);
Every time a click happens, it will choose a random frequency between 100Hz and 8000Hz.

### Pulse.ar(f)
It generates the square wave pulses.

### Decay.kr(t,0.02)
It creates fast decays at 0.02 seconds.

### *10
It multiplies the signal amplitudes by 10 times.

### .dup(2)
It duplicates the mono signals into stereo signals.

### Out.ar(0,...)
It sends the sounds to the audio output.

### {...}.play;
It plays the sounds.

## Problems I Faced and How I Overcame Them

### Syntax Errors
I got syntax errors by forgetting to add ";" and trying to reduce the characters by changing decimal numbers like "0.02" to ".02". I read the error messages and they pointed me to my errors, so I just immediately fixed them.

### Character Limits
I decreased my characters by changing numbers like "8000" to "8E3" and declaring the variables at first so I didn't need to type 4 "var". I increased my characters by adding the "*10" to amplify the sounds. 