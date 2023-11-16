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

`\newcommand{\vek}[1]{\mathbf{#1}}`

To the preamble of this note and have it work?

\[
\newcommand{\vek}[1]{\mathbf{#1}}
\]

$$
\vek{X}
$$

Doesn't seem so...
What If I just want to add a command that doesn't require arguments?

$$
\newcommand*{\Ham}{\hat{H}}
\Ham
$$

Nope!

what about the `def` commmand?

$$
\def\Ham{{\hat{H}}
$$

$$
\Ham
$$

window.MathJax = {
  tex: {
    macros: {
      RR: "{\\bf R}",
      bold: ["{\\bf #1}", 1]
    }
  }
};

$$
\RR
$$