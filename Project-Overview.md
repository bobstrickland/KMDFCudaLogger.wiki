<h1 class="western">Overall Structure</h1>
<p style="margin-bottom: 0in; line-height: 100%">	The project is
broken into 2 main parts, a Kernel Mode Driver Framework (KMDF)
driver which finds and extracts the keystroke buffer, and a user-mode
CUDA program which watches the extracted buffer and then does
something with it.</p>
<h2 class="western">KMDF Driver</h2>
<p style="margin-bottom: 0in; line-height: 100%">	The Driver does the
work that can only be done inside the kernel &ndash; dealing with the
USB keyboard device and its related keystroke buffer.  The Driver is
split into 3 parts: 
</p>
<ul>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">The Driver
	Entry piece with finds the Keystroke Buffer and sets up a Control
	Device</p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">The Control
	Device which listens for input and a memory pointer from the CUDA
	program and sends it to be remapped by the Page Table Manipulation
	piece</p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">The Page
	Table Manipulation part which takes two memory addresses supplied to
	it by the Control Device and alters the page table entry of the one
	supplied by the CUDA program to point to the address of the
	Keystroke Buffer.</p>
</ul>
<h2 class="western">CUDA Program</h2>
<p style="margin-bottom: 0in; line-height: 100%">	The CUDA program
runs in user-mode and does the actual logging of the keystrokes.  The
CUDA program operates by doing the following (note that the first 2
steps may no longer be necessary, but they have not yet been fully
evaluated and removed):</p>
<ul>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">Discovering
	the offset of the Keystroke Buffer from the KMDF Driver</p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">Constructing
	a pointer with a matching offset</p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">Passing this
	pointer to the KMDF Driver so it can be remapped to the Keystroke
	Buffer</p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">Launching a
	method to be executed by the GPU which reads this buffer (via DMA)
	and does something with it. 
	</p>
</ul>
<h1 class="western">Finding the Keystroke Buffer</h1>
<p style="margin-bottom: 0in; line-height: 100%"><span id="Frame1" dir="ltr" style="float: left; width: 3.56in; height: 4.82in; border: none; padding: 0in; background: #ffffff">
	<p style="margin-top: 0.08in; margin-bottom: 0.08in; line-height: 100%">
	<img src="http://i58.tinypic.com/t71zit.png" border="0" alt="Device Tree"  align="left"><br clear="left"><font size="3" style="font-size: 12pt"><i>Illustration
	1: Device Tree</i></font></p>
</span>	In the following example (please see illustration 1), the USB
keyboard is represented by <font face="Consolas, monospace">\Device\KeyboardClass2</font>
and there was also a PS/2 keyboard represented with
<font face="Consolas, monospace">\Device\KeyboardClass0</font>
(ignore <font face="Consolas, monospace">\Device\KeyboardClass1</font>
as it's irrelevant to this discussion).
</p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%">	The first method I
used for getting to the keyboard was to call <font face="Consolas, monospace">IoAttachDevice</font>
to attach <font face="Consolas, monospace">\Device\KeyboardClass0</font>.
 Once I had that keyboard device, I was able to get its driver,
<font face="Consolas, monospace">\Driver\kbdclass.</font>  Once I had
the driver I was then able to get \Device\KeyboardClass2 from there.</p>
<p style="margin-bottom: 0in; line-height: 100%">	<font face="Consolas, monospace">IoAttachDevice</font>
will not attach to a USB keyboard because there are security measures
in place to prevent it.</p>
<p style="margin-bottom: 0in; line-height: 100%">	Once I had the
keyboard I was able to attach my driver to it and hook into it IRP
stack.  As soon as a key was pressed, the method I had hooked into it
could see the keystroke.  I copied the memory address with the
keystroke data and saved it away for later use.</p>
<p style="margin-bottom: 0in; line-height: 100%">	The obvious problem
with this approach is that it only works when the user also has a
PS/2 keyboard.</p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%">	The secon<font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">d
method I went for was based upon an unpublished API call,
</font></font><font color="#000000"><font face="Consolas, monospace"><font size="3" style="font-size: 12pt">ObReferenceObjectByName</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">
which allowed be to directly grab </font></font></font><font color="#000000"><font face="Consolas, monospace"><font size="3" style="font-size: 12pt">\Driver\kbdclass</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">
and from there I was able t</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">o
get </font></font></font><font color="#000000"><font face="Consolas, monospace"><font size="3" style="font-size: 12pt">\Device\KeyboardClass2</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">
and the key strokes.</font></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">	I
found something really curious once I had extracted the keystroke
buffer for </font></font></font><font color="#000000"><font face="Consolas, monospace"><font size="3" style="font-size: 12pt">\Device\KeyboardClass2</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">
from the kernel.  The key pressed was blank!  I could see the key-up
and key-down, but I could no longer see what key had been pressed! 
Further testing demonstrated that every so often I was able to see
the key pressed, but most of the time I could no</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">t</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">.
 </font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">It
appeared that the memory address I had would contain the keystroke
for a brief instant, probably just until the IRP had completed
passing through the attached drivers, and then it was being cleared.</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">
 This is not how I understood the USB keyboard buffer to behave &ndash;
so either:</font></font></font></p>
<ul>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">I
	had the wrong buffer</font></font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">T</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">he
	buffer was being wiped by the kernel after the IRP was complete, or</font></font></font></p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%"><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">S</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">omething
	else was going on preventing me from reading the memory.</font></font></font></p>
</ul>
<p style="margin-bottom: 0in; line-height: 100%"><span id="Frame2" dir="ltr" style="float: left; width: 5.06in; height: 2.93in; border: none; padding: 0in; background: #ffffff">
	<p style="margin-top: 0.08in; margin-bottom: 0.08in; line-height: 100%">
	<img src="http://i57.tinypic.com/amrvwx.png" border="0" alt="Un-Named Device" align="left" ><br clear="left"><font size="3" style="font-size: 12pt"><i>Illustration
	2: Un-Named Device</i></font></p>
</span><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">	</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">After
some more digging through the memory, and setting up the driver to
accept memory addresses to display alongside the keystrokes, I did
finally discover a memory location that not only held the most recent
keystroke, but kept it.  The problem was that this address didn't
seem reachable from anything I had captured yet.</font></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%">	Looking back at the
Device Tree (Illustration 1 again) I noticed another place containing
<font face="Consolas, monospace">\Device\KeyboardClass2</font> &ndash;
2 levels below <font face="Consolas, monospace">\Driver\kbdhid.</font>
 With an unnamed device between them.  I was able to find a pointer
in the device extension of this device to another data object which
contained the actual memory address for which I was looking.</p>
<p style="margin-bottom: 0in; line-height: 100%"><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">	</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">I
was unable to find a way to reach the unnamed device from </font></font></font><font color="#000000"><font face="Consolas, monospace"><font size="3" style="font-size: 12pt">\Device
\KeyboardClass2</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">.
 Backing up a step I realized I could grab </font></font></font><font color="#000000"><font face="Consolas, monospace"><font size="3" style="font-size: 12pt">\Driver\kbdhid</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">
instead of </font></font></font><font color="#000000"><font face="Consolas, monospace"><font size="3" style="font-size: 12pt">\Driver\kbdclass</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">
and that would lead me straight to</font></font></font><font color="#000000"><font face="Consolas, monospace"><font size="3" style="font-size: 12pt">
\Device \KeyboardClass2.</font></font></font></p>
<p style="margin-bottom: 0in; line-height: 100%"><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">	</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">Since
the correct buffer address was </font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">also
</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">un-related
to the interrupt, I no longer needed to hook my driver into it, nor
did I need to wait for a keystroke to begin watching the buffer.</font></font></font></p>
<h1 class="western"><br/>
<br/>

</h1>
<h1 class="western"><br/>
<br/>

</h1>
<h1 class="western">Extracting the Buffer</h1>
<p style="margin-bottom: 0in; line-height: 100%">	Extracting the
buffer from the Kernel requires getting a pointer from a user-mode
program and altering the page table to point to the memory address of
the buffer.  The 3 main parts to this are:</p>
<ul>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">Rewrite the
	PTE</p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">Flush the TLB</p>
	<li/>
<p style="margin-bottom: 0in; line-height: 100%">Update the
	PFN Database</p>
</ul>
<h2 class="western">Rewriting the Page Table</h2>
<p style="margin-bottom: 0in; line-height: 100%">	There are 3
different page table layouts we could encounter &ndash; I am only
dealing with 2 of them: vanilla 32-Bit and 32 bit Physical Address
Extension (PAE).  With either addressing scheme the last 12 bits (for
small pages) of the address are the offset within the page.</p>
<h3 class="western">32-Bit Addressing</h3>
<p style="margin-bottom: 0in; line-height: 100%">	In regular 32-bit
addressing the other 20 bits are split into a 10 bit Page Directory
Entry and a 10 bit Page Table Entry.  To find the Page Directory
Entry one begins at the base address for the Page <font size="3" style="font-size: 12pt">Directory
(</font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">0xC0300000</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">)</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">
and adds the product of the Entry # with the Page Directory Entry
size (4 bytes.)  This </font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">address
</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">gives
a location to the Page Table </font></font></font>
</p>
<h3 class="western">Physical Address Extension</h3>
<p style="margin-bottom: 0in; line-height: 100%">	In PAE addressing
the remaining 20 bits are split into 3 pieces.  The first 2 are the
Page Directory Pinter Index, the next 9 are the Page Directory Entry,
and the last 9 are the Page Table Entry.  When traversing these
tables in physical memory this is significant because the Page
Directory Pointer tells you which (of 4) page directories one should
use, and then the rest goes on from there.  The way this is
implemented, the Page Directories are stacked back to back in virtual
space.  What this means is that when operating with virtual
addresses, one can simply use the left 11 bits as if they were a Page
Directory Entry and then the rightmost 9 bits as the Page Table
entry.  Additionally the size of each table entry (PDE and PTE) is 8
bytes, which, in turn, requires the Page Directory to begin at a
later address  <font size="3" style="font-size: 12pt">(</font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">0xC0</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">6</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">00000</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">)</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">.</font></font></font></p>
<h3 class="western">Large Pages</h3>
<p style="margin-bottom: 0in; line-height: 100%">	The other issue
that came up during development was that on some machines the buffer
was located in a large page &ndash; so rather than remapping the PTE
entry to match the kernel PTE, I needed to work on the PDE instead. 
I also needed to use the rightmost 21 bits as the offset, since there
was no PTE entry to examine.  This turned out to be a dead end as I
eventually stopped trying to rewrite to make the client match the
kernel, but instead computed what the PFN address needed to be for
the client's offset.  If I didn't have easy access to a call for
getting the physical address for the kernel pointer, I would need to
do it by hand, which would require paying attention to the page size
and stopping at the PDE instead of navigating all the way to the PTE.</p>
<h2 class="western">Flushing the Translation Lookahead Buffer</h2>
<p style="margin-bottom: 0in; line-height: 100%">	This is the one
singular piece of this which has to happen in assembly.  Since I'm
only dealing with 32-bit systems I can do this in-line.  A 64-bit
version should not be that difficult to accommodate, but it is
outside the scope of my current work.</p>
<h2 class="western">Updating the PFN Database</h2>
<p style="margin-bottom: 0in; line-height: 100%">	Windows keeps track
of how many pointers reference a given address in the PFN Database.  
When a new pointer references a PFN, the counter is increments, and
when that pointer is derefrenced, the number is decremented.  When
the counter reached 0, that memory is made available for reuse.</p>
<p style="margin-bottom: 0in; line-height: 100%">	This &ldquo;Database&rdquo;
is just a collection of bytes of a fixed size, one collection for
every PFN stacked in order on top of each other.  For a given PFN,
the address of its Database Entry can be found by going to the base
addre<font size="3" style="font-size: 12pt">ss (</font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">0x83A00000</font></font></font><font size="3" style="font-size: 12pt">
in</font> the case of my &ldquo;victim&rdquo; machine) and adding
that address to the product of the PFN and the PFN entry size (<font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">0x</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">18</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">
</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">for
a 32 bit machine, and </font></font></font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">0x1C</font></font></font><font color="#000000"><font face="Liberation Serif, serif"><font size="3" style="font-size: 12pt">
for a PAE machine.</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="3" style="font-size: 12pt">)</font></font></font>
 The problem of automating the discovery of the PFN Database base
address is not one I've taken on &ndash; the address is subject to
change with each OS release, and, from what I've read, each service
pack.</p>
<h1 class="western">Reading the Buffer</h1>
<p style="margin-bottom: 0in; line-height: 100%">	Currently the
buffer is simply read and each character is output to the screen.</p>
<h2 class="western">CUDA reading via DMA</h2>
<p style="margin-bottom: 0in; line-height: 100%">	The point behind
this project was to use the GPU to read the keyboard buffer via DMA
and then do something with it. 
</p>
<h2 class="western">WIN32 reading via pointer</h2>
<p style="margin-bottom: 0in; line-height: 100%">	The buffer can be
also be read by a plain old console program, once it has a pointer to
it.  I assume that the repeated reads of this address will be noticed
whereas reading it from the video card won't.</p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>
<p style="margin-bottom: 0in; line-height: 100%"><br/>

</p>