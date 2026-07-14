# Flappy Bird (Python + Pygame)

A simple clone of Flappy Bird built with Python and Pygame. The bird flaps, the pipes scroll by, and every pipe you pass adds a point to your score. If you hit a pipe, the ground, or fly off the top of the screen, the game restarts.

This was built while following a game development course by Hashtag Treinamentos, as a way to practice Python, object-oriented programming, and basic game logic (movement, collision, animation).

![Gameplay screenshot](screenshots/gameplay.png)

## How it works

- **Bird**: falls due to "gravity" and jumps when you press Space. It rotates up when jumping and down when falling, and its wings flap through a small animation loop.
- **Pipes**: spawn at random heights and move left across the screen. Passing a pipe adds a point.
- **Ground**: scrolls continuously to give the illusion of the bird moving forward.
- **Collision**: uses pixel-based masks (not just rectangles), so the hitboxes follow the actual shape of the bird and pipes.

## Controls

- **Space** — flap / jump
- **Close the window** — quit the game

## Requirements

- Python 3
- Pygame

Install Pygame with:

```bash
pip install pygame
```

## Running the game

```bash
python flappybird.py
```

Make sure the `imagesfb` folder (with the bird, pipe, background, and ground images) stays in the same directory as `flappybird.py`, since the game loads the images from there.

## Project structure

```
FlappyBird/
├── flappybird.py
└── imagesfb/
    ├── bird1.png
    ├── bird2.png
    ├── bird3.png
    ├── pipe.png
    ├── base.png
    └── bg.png
```

## Code walkthrough

Here's what each part of `flappybird.py` does, in plain terms.

### Loading the images

```python
IMAGEM_CANO = pygame.transform.scale2x(pygame.image.load(os.path.join("imagesfb", "pipe.png")))
IMAGEM_PASSARO = [
    pygame.transform.scale2x(pygame.image.load(os.path.join("imagesfb", "bird1.png"))),
    pygame.transform.scale2x(pygame.image.load(os.path.join("imagesfb", "bird2.png"))),
    pygame.transform.scale2x(pygame.image.load(os.path.join("imagesfb", "bird3.png"))),
]
```

At the top of the file, all the images (bird, pipe, background, ground) are loaded once and made twice as big, since the original pictures are small. The bird has 3 versions of itself (`bird1`, `bird2`, `bird3`), showing the wings in different positions, and the game switches between them to make it look like the bird is flapping.

### The bird (`Passaro`)

This is the piece that controls how the bird falls and jumps:

```python
deslocamento = 1.5 * (self.tempo ** 2) + self.velocidade * self.tempo
```

`tempo` just counts how many frames have gone by since the last jump. This line makes the bird fall faster and faster the longer it's been falling, like real gravity. When the player presses Space (`pular`, meaning "jump"), the bird's speed becomes negative, which pushes it up, and `tempo` goes back to 0 so it starts building up fall speed again.

There's also code that tilts the bird up when it jumps and slowly rotates it down as it falls, which just makes the movement look a bit more natural instead of the bird staying flat all the time.

The flapping animation works with a simple counter (`contagem_imagem`) that switches between the 3 bird images after a set number of frames.

### The pipes (`Cano`)

```python
def definir_altura(self):
    self.altura = random.randrange(50, 450)
    self.pos_topo = self.altura - self.CANO_TOPO.get_height()
    self.pos_base = self.altura + self.DISTANCIA
```

Every time a new pipe is created, it picks a random height for the gap the bird needs to fly through. The top pipe is just the same pipe image flipped upside down, and the bottom pipe is placed a fixed distance below it.

For checking if the bird hit a pipe, the game doesn't just compare rectangles — it compares the actual shape of the images (ignoring the transparent parts):

```python
def colidir(self, passaro):
    passaro_mask = passaro.get_mask()
    topo_mask = pygame.mask.from_surface(self.CANO_TOPO)
    base_mask = pygame.mask.from_surface(self.CANO_BASE)
```

This makes the collision feel fair — the bird only "dies" when it actually touches the visible part of a pipe, not just when its invisible bounding box overlaps.

### The ground (`Chao`)

The ground image is drawn twice, side by side. Both copies scroll to the left at the same time, and whenever one of them goes completely off-screen, it gets moved back to right after the other one. With just two images taking turns like this, the ground looks like it's scrolling forever.

### The game loop (`main`)

This is where everything comes together, running over and over, about 30 times per second:

1. **Check input** — did the player press Space (jump) or close the window (quit)?
2. **Move everything** — update the bird's position, the ground, and the pipes.
3. **Check collisions and score** — see if any bird touched a pipe, and if a bird made it past a pipe, add a point and create a new pipe.
4. **Clean up** — remove pipes that went off the left side of the screen, and remove birds that hit the ground or flew too high.
5. **Draw the frame** — background first, then birds, then pipes, then the score, then the ground on top.

The code keeps birds in a list (`passaros`) even though the game only creates one bird to start. That's just a way of leaving room to add more birds later without rewriting everything.

## Credits

Built for learning purposes, following the Flappy Bird mini-course by [Hashtag Treinamentos](https://www.hashtagtreinamentos.com/).

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
