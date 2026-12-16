
# p5-flipdots

FRFF Grant #2025-001 Final Report • Golan Levin, December 2026

![flipdots_classroom_best.jpg](img/flipdots_classroom.jpg)

[**p5-flipdots**](https://github.com/golanlevin/p5-flipdots/) is a programming toolset and pedagogical framework for the real-time control of an [Alfa-Zeta XY5 flip-dot display](https://flipdots.com/en/products-services/flip-dot-boards-xy5/) using p5.js. The project was developed for Golan Levin’s Fall 2024 *Creative Coding* course at Carnegie Mellon University, in which undergraduate art and design students were tasked with developing generative animations for a 28×14-pixel electromechanical display.

Levin writes:

> Flip-dot displays are widely used in transportation signage. It occurred to me that the uniquely unforgiving constraints of this type of display — its inherently binary format, its low resolution, its electromechanical lag and physicality, even the noise it makes — could help defamiliarize students’ relationships with graphics programming operations, and allow them to have a fresh encounter with the process of making animated visuals with code.

The project investigates new pedagogical approaches to introducing students to shader programming, an increasingly important technique in computational art and design that requires a substantially different way of thinking about graphics. Whereas introductory creative-coding environments typically involve issuing sequential instructions to draw geometric shapes, shader programming asks students to formulate mathematical relationships that determine the appearance of individual pixels. The flip-dot display, with its radically limited colors and resolution, provides a particularly legible environment in which to introduce the principles of this data-parallel approach to computation.

To support this investigation, the project developed *Ptixy*, a minimalist creative-coding environment inspired by Martin Kleppe’s [tixy.land](https://tixy.land/). In Ptixy, students write a single-line JavaScript expression that governs the state of every pixel in the display as a function of its position, the passage of time, and the states of pixels in the preceding animation frame. The succinctness of this format encourages rapid experimentation with mathematical relationships, logical operations, cellular automata, and computational feedback, while postponing the technical complexities of learning a dedicated shader programming language.

![p5_flipdots_loop.gif](img/p5_flipdots_loop.gif)

An underlying premise of the project is that purposefully constrained computational media can be productive instruments for learning. In an era of increasingly high-resolution, high-fidelity computer graphics, the flip-dot display offers a counterexample: an impoverished visual medium with a remarkably rich material and sensory presence. Its moving components make computational processes physically manifest, transforming otherwise abstract mathematical operations into visible and audible mechanical events. Through this encounter, the project explores how the material circumstances of computation can inform both the teaching of programming and the development of an artistic vocabulary.

The resulting software toolkit includes an interactive programming environment; a presentation system for exhibiting collections of generative animations; software for transmitting the contents of conventional p5.js sketches to the display; and digital fabrication files for constructing a custom display enclosure. These resources are freely available online to support further experimentation by artists, educators, and students.

p5-flipdots was developed by [Yon Maor](https://www.linkedin.com/in/yonmaor/) and [Golan Levin](https://art.cmu.edu/people/golan-levin/) with support from the Frank-Ratchye Further Fund and the Frank-Ratchye STUDIO for Creative Inquiry at Carnegie Mellon University. Complete software and technical documentation are available at: [github.com/golanlevin/p5-flipdots](https://github.com/golanlevin/p5-flipdots/).




