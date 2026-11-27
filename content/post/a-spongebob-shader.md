---
title: "A Spongebob Shader"
date: 2026-11-21T08:05:29+05:30
draft: false
tags:
- Trigonometry
- Shaders
- WebGL
---

I have been meaning to write about this for months now but it feels too trivial and I put it off.
Well, here's  how I stumbled upon the spongebob shader: I was playing around with the equation of a squircle

$$ x^4 + y^4 = 1 $$

![A classic squircle](/spongebob-00.png)

when I factored out the x and y raised to the powers of 4 as a square of squares.

$$ x^2 \cdot x^2 + y^2 \cdot y^2 = 1 $$

It helps to think of each squared term like $x^2$ as energy or intensity from a physics perspective.

We can make the corners wavy if we turn one of the intensities sinusoidal.

$$ x^2 \cdot sin(x)^2 + y^2 \cdot sin(y)^2 = 1 $$

These can still be thought of as intensities since $sin(x) \in [-1, 1]$ and $sin(x)^2 \in [0, 1]$ is a strength between 0 and 1.

Which gives us ... yet another squircle with many islands around it. The waves essentially shunt off in the gaps between these islands.

![Yet another squircle with islands around it](/spongebob-01.png)

To make the waves more _frequent_, we simply make the sine go $ 6 \pi $ radians or two full rotations every 1 unit step in the x or y direction.

The $ 6 \pi $ is an artistic choice, using one full rotation of $ 2 \pi $ radians would make the edges less wavy.

$$ x^2 \cdot sin(6 \pi x)^2 + y^2 \cdot sin( 6 \pi y )^2 = 1 $$

Now to get rid of the we can constrain the range of $x$ and $y$ to $ |x| < 1.1$ and $|y| < 1.1 $.

You'll have to mess around to find the upper bound like $1.1$ if you used a different wave frequency.

That's it, behold the spongebob shader!

![The spongebob shader using the above equations in desmos](/spongebob.png)
