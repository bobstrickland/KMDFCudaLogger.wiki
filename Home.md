Welcome to the KMDFCudaLogger wiki!

This is a proof-of-concept keylogger for USB keyboards.  Ya I know, there a a million of these out there, and mine's not particularly amazing.  Especially since I really know very little C and waaay less assembly.  Oh, and I've written almost nothing in my life for the Windows platform.

So what's interesting about this then?  Well, it's not complete yet, but the intent is to do some evil things in Windows Kernel space (with a KMDF framework driver) that passes a data address to a CUDA program which will run on the target PC's video card.  At that point the driver should unload and the non-CUDA client program terminates and then the key logger will invisible to the OS.

Here's the first paper I saw on this, [You Can Type, but You Can’t Hide: A Stealthy GPU-based Keylogger](http://www.cs.columbia.edu/~mikepo/papers/gpukeylogger.eurosec13.pdf)

Then there was [DAGGER](http://www.researchgate.net/publication/235004291_Understanding_DMA_Malware)

Pretty much the approach taken by everyone so far is to get in and scan memory looking for the USB keyboard buffer.  I think I've found an easier way by simply hooking the keyboard driver and walking down to the keyboard device, waiting for a keystroke, and then I've got the buffer.  Maybe.

This is a ways away from working yet, and I only partly know what I'm doing.

Of course the goal is to come up with more ways to exploit accessing memory via DMA so that detection tools can be written to prevent this nonsense from happening.  I think there are a few available so far - I may put up links to them in the future once I get around to it.  Probably over Christmas break.