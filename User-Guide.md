# User Guide
This guide is meant to introduce and guide you through my Honours Project demonstration software. 
## The Demonstration Software
The attached software contains the Busines Logic that attempts to analyse data, as well as a simple GUI and a data generator, in order to demonstrate this analysis and the concepts it makes use of.

### Running the Demonstration
The demonstration software is completely contained in the `run.jar` that should come with this guide and requires [Java 11](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html) [^1]. With Java installed and registered in your System Path you can type `java -jar run.jar` from commandline. This should work similarly on Linux. If you have any issues with Java, here are some guides that should cover your operating system:
* [Windows Platforms](https://docs.oracle.com/en/java/javase/11/install/installation-jdk-microsoft-windows-platforms.html#GUID-61460339-5500-40CC-9006-D4FC3FBCFC0D)[^2]
* [Linux Platforms](https://docs.oracle.com/en/java/javase/11/install/installation-jdk-linux-platforms.html#GUID-737A84E4-2EFF-4D38-8E60-3E29D1B884B8)[^3]
* [MacOS](https://docs.oracle.com/en/java/javase/11/install/installation-jdk-macos.html#GUID-2FE451B0-9572-4E38-A1A5-568B77B146DE)[^4]
### What the Software Can Do
In the software you will see three sections. On top there are four text fields to define the data set, below you can select properties the generated data will have, and below that you will see the generated data and the analysis.
#### Define a Data Set
The data will be generated starting at `x=base`, the first parameter you can define. Data points will be generated a distance of `step` apart, with a total number of `length`.  Finally, the `precision` parameter tells the analyser roughly how noisy the data can be expected to be. **This does not influence the noise that your data is generated with**, rather, it influences what noise is expected when analysisng the generated data. Low precision (i.e. a high value like 50) means that very strong noise will be ignored, but it may impact on the analyser's ability to correctly classify functions. High precision (i.e. a low value like 10^-10^) makes analysis very exact, but makes it extremely sensitive to noise in the data.
#### Generating Functions
Below the text fields you can select the function you wish to generate. You can play around with constant data, linear functions, parabolas and cubic functions on the left. These are all polynomial and very trivial to analyse. If you select more than one the data will be split between these functions with sharp transitions. In the graphs below you should be able to see these functions, and below that an anlysis. Parabolic sections in the data, for example, will be marked as `3` (2+1). Note, when you select more than one function, how the transition between them is marked in the second graph as `0`. This identifies it as a `point of interest`, where something interesting happens and further analysis should be conducted.

After familiarising yourself with the interface and its polynomials, you can try some options on the right. First, the bottom two options `Bias` and  `Noise` will affect what data you are already generating. You can try generating a `Constant` with some `Noise`, and you may see slight variations within the data points. Try adjusting the `precision` above to see how the analyser reacts to noise at different settings.

The `Bias` option introduces a jump in the data points, something that is common when sensors are knocked off their true setting, or some other imperfection in the sensor occurs suddenly. You may call this a *systematic error*. All data points after the jump are shifted up or down by some constant value. The analyser detects this and marks the point of the jump as a `point of interest`. for further analysis, where it can be easily adjusted for. 

You can see how the analyser reacts to completely random data with the `Random` option. It may attempt to find some patterns in the chaos, but by enlarge should classify it as `undefined` at `-5`. You can probably appreciate the role of `precision` if you try setting it to `100` on `Random`.

Lastly, there is an option to generate exponentiall data. The `Exponential` option is not very kind to the analyser though. First of all, it is impossible to display it well on the first graph. Secondly, exponentials *level off* in a way that makes them indistinguishable from a constant value. This is a mathematical property that the analyser can do nothing about. But most significantly, it can be difficult for the analyser to handle the large number differences in the truly exponential segments of data. They may be classified as `Exponential` at `-1`, but more often than not will simply be `undefined`. This may have something to do with floating point precision and could be accommodated, at great cost to the processing power, with more precise data types (perhaps Java's `BigDecimal` class), but is currently considered imperfect.

## Source Code
Currently, the code can be found [on my GitHub](https://github.com/SonkeWohler/analyser)[^5], feel free to take a look.

## Background
The idea behind this Project is to analyse data sets purely mathematically, making use of derivatives. If you are not familiar with derivatives try [this Khan Academy presentation](https://www.khanacademy.org/math/ap-calculus-ab/ab-differentiation-1-new/ab-2-1/v/derivative-as-a-concept)[^6] or [this Wolfram article](http://mathworld.wolfram.com/Derivative.html)[^7].  Of course here a numerical derivative is used.

This analysis works on a low level, analysing trace by trace, and is intended to provide information that may later be used by higher level analysis, which would grow increasingly complex. 

It simply takes the derivative between data points, then the derivative between derivative points, and so on, typically to a depth of 10 (the `maxDepth`). If the data set follows a polynomial function the derivative will become zero eventually, and the depth where it does (the `derivDepth` will correspond to the degree of the polynomial, which tells you what the underlying equasion looks like. From here it is rather trivial to fit the correct equasion to the data.

Other functions, like the [exponential](https://en.wikipedia.org/wiki/Exponential_function)[^8], can be converted to polynomials, for example by taking the natural logarithm. This allows, theoretically, to classify a wide range of functions. As you can see above, problems do occur in this analysis, but it is principally possible. 

I should point out that, rather than offering a solution to all functions, this method allows detecting polynomials very well, and offers some suggestions for exponentials and inverse functions. It is not intended to stand by itself, but rather fill out gaps between other existing methods of analysis. As stated previously, fitting data to a known curve is rather trivial, and has been implemented countless times, even in the famous *Excel*. Also, some functions, in particular [trigonometric ones](http://mathworld.wolfram.com/Sine.html)[^9], are better suited to [Fourier Transform](http://www.thefouriertransform.com/)[^10] analysis, and would become very messy if analysed with the here described method.

[^1]:https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html
[^2]:https://docs.oracle.com/en/java/javase/11/install/installation-jdk-microsoft-windows-platforms.html#GUID-61460339-5500-40CC-9006-D4FC3FBCFC0D
[^3]:https://docs.oracle.com/en/java/javase/11/install/installation-jdk-linux-platforms.html#GUID-737A84E4-2EFF-4D38-8E60-3E29D1B884B8
[^4]:https://docs.oracle.com/en/java/javase/11/install/installation-jdk-macos.html#GUID-2FE451B0-9572-4E38-A1A5-568B77B146DE
[^5]:https://github.com/SonkeWohler/analyser
[^6]:https://www.khanacademy.org/math/ap-calculus-ab/ab-differentiation-1-new/ab-2-1/v/derivative-as-a-concept
[^7]:http://mathworld.wolfram.com/Derivative.html
[^8]:https://en.wikipedia.org/wiki/Exponential_function
[^9]:http://mathworld.wolfram.com/Sine.html
[^10]:http://www.thefouriertransform.com/