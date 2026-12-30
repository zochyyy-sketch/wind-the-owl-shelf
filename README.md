# Wind the Owl

A small game for the browser. Walk around a wooden owl. She never takes her eyes off you, so her neck winds up like a toy. Stop, and she lets go.

Play it: https://zochyyy-sketch.github.io/wind-the-owl-shelf/

- One lap: she hops. Two laps: she lights the lamp. Three laps: she hangs the moon. Then she walks around you.
- Drag, tap, use the arrow keys or the mouse wheel. If you do nothing, she plays the whole story alone.
- "Who else can you wind up?" opens a shelf with nine things and six owls. The page looks for a neck in each of them while you wait. The proud owl has none, and she refuses.

Open `index.html` through a web server, or turn on GitHub Pages for this folder. All paths are relative and nothing is loaded from other sites.

## What is AI and what is not

- The six owls, the goose on the tower and the nine things were generated with **Hyper3D** (Rodin Gen-2.5, High, text to 3D). They came as solid pieces without bones or joints.
- The page finds the neck with ordinary arithmetic in our own code. It measures the figure in slices, looks for a narrow place between two thicker ones, cuts the mesh there and twists it on the graphics card. No AI runs in the page.
- The code, the texts and the sounds were written with **Claude Code**, an AI by Anthropic. The sounds are made in your browser. There is no recorded sound and no music.
- The idea follows an old English and Welsh tale about walking around an owl.

Entered by Ladislav Palocsányi, Slovakia, 2027.

## Licences

See `licenses/README.txt`.
