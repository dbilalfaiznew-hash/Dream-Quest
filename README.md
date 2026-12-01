# Dream Quest

A neural game engine for a Legend of Zelda-style action RPG that we can play, prompt, edit from the inside, and train agents in.

Project page: `index.html` (served with GitHub Pages).

- **World model:** gameplay generated frame by frame from recent frames and button presses.
- **Prompting:** world events requested in natural language.
- **Internal control:** activation steering and activation transplants.
- **Agents:** trained from scratch inside the world model, evaluated in the real game.
- **Planning:** a language model that schedules world events, and one that chooses tactics for the learned agents.

The underlying game is an openly licensed (CC0) Zelda-style Python game by Clear Code, with art by Pixel-boy and AAA.
