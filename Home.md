$$\newcommand{\Ham}{\hat{H}}$$

Welcome to the test-repo wiki! This wiki is created mainly for frederikwi to test the capabilities of githubs wiki-functionality.

Does equations in MathJax work?

$$
\int_0^tf(t)dB(t) = \lim_{\Delta t \rightarrow 0}\sum_{i=0}^{t/\Delta t}f(i\Delta t)[B((i+1)\Delta t))-B(i\Delta t)]
$$

Yes!

What about quantum notation using `\braket`?

$$
\braket{\phi|\psi}
$$

Works out of the box!

What about my own custom commands? can I add the line

`\newcommand{\Ham}{\hat{H}}`

To the preamble of this note and have it work?

$$
\Ham
$$

Nope!
I have tried many things. it seems as though Github wiki simply doesn't support defining new TeX commands.