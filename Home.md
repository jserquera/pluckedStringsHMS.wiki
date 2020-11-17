Welcome to the pluckedStringsHMS wiki!

Functioning explained below. 

The Cellular Automata (CA) part is not implemented here, so we are missing a lot of fun. From the CA a sequence of histograms was computed. It is in the “histograms.txt” file. Each histogram of the sequence is written in a new line of the .txt. There are 19 bins for each histogram, or txt line. (You will see 20 oscillators, the last one is useless here).

So, without the CA, this patch is really an additive instrument. The envelopes, or histograms can be used with other synthesis methods. For example, the same histograms could control a subtractive synthesis engine, or other methods.

When the [rewind( message is activated, each line of the histogram.txt is read at the [metro] speed. So, the duration of the notes can be changed here, in the [metro] speed. (I like longer sounds for this instrument). Then, the amplitude of each [osc] is modified by the histogram values that are being sent. You can view the amplitude evolutions by clicking the [pd visual] object in the patch. 

The 19 [osc] follow the harmonic series. If you modify the ratios you can create other timbres.

The histogram evolution resembles the spectral evolution of certain sounds. (This was the main discovery of my research) For example, the higher harmonics are short lived, and only present in the attack.

Ideally, with the CA part, each note that is played would use a different histogram sequence, which would be similar but not identical. These variations are interesting for the ear. With this patch that effect could be achieved adding random variations to the histogram values.
