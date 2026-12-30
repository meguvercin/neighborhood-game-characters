# Characters for a neighborhood life game

3D characters for a PC game about everyday life in a Turkish neighborhood, co-developed by two people in Unreal Engine.

The game is in development, has no final name and is not on Steam yet. The models, textures and scripts are private. This page shows some of the characters and how I make and check them. I am happy to show more on a call.

<img src="images/concept-to-model.webp" width="800" alt="A concept portrait of a young woman with long hair and freckles, followed by the 3D model with a neutral face and with a smile.">

*Aylin, the newest character, still being refined. Concept image on the left, 3D model on the right. All characters are fictional.*

## The goal

The game needs people you could meet on a real street: a shopkeeper, a mechanic, a neighbor, a few young men on the corner. Each one should be easy to recognize from a distance and still hold up in a conversation close to the camera.

More than ten characters have a first 3D version so far.

## How a character is made

```mermaid
flowchart LR
    A[Idea and personality] --> B[Concept images]
    B --> C{My choice}
    C -- change --> B
    C -- approved --> D[3D model in Blender]
    D --> E[Measured checks]
    E --> F{My review}
    F -- fix --> D
    F -- approved --> G[Skeleton and animation]
    G --> H[Unreal Engine]
```

1. **Idea.** I decide who the person is, what they do in the story and how that shows in their face, clothes and posture.
2. **Concept.** An image model draws the character from several sides. I pick a version or ask for changes.
3. **Model.** The body, face, clothes and hair are built in Blender with scripts and AI tools.
4. **Checks.** Scripts measure the model, and renders show it from many angles.
5. **Review.** I look at every part and send it back until it matches the idea.
6. **Movement.** The character gets the game skeleton, hand poses and animations.
7. **Engine.** My co-developer brings the finished character into Unreal Engine.

## One character, two versions

<img src="images/version-1-and-2.webp" width="700" alt="Aylin's first version on the left and second version on the right. The second has lower, fuller eyebrows, a wider mouth and a calmer look.">

*Version 1 on the left, version 2 on the right.*

The first version of Aylin was close to the concept, but not close enough. Comparing it with the drawing showed why: the eyebrows sat a few millimeters too high, the mouth was too narrow and the chin was too thin. There were also dark marks around the lips that only showed up close. All of this was corrected in version 2, and every facial expression was updated with it.

The hair took another round. I did not want dark roots, so three options were rendered side by side and I chose the middle one.

<img src="images/hair-colors.webp" width="700" alt="The same character with three hair colors from two angles: dark roots, light brown roots and fully blond.">

What I learn on one character goes into the next. I may rework the older ones with what Aylin taught me.

<img src="images/characters.webp" width="700" alt="Three game characters side by side: a shopkeeper in a green apron, a greengrocer in a purple apron and a mechanic in blue overalls.">

*Earlier characters: the shopkeeper, the greengrocer and the mechanic.*

## Two problems worth describing

### Holding a key ring

The mechanic hands a bunch of keys to the player. Work on an earlier prop had shown that measuring only the fingers is not enough, because a thin object can slip between the measured points. So here points on the keys were tested as well, to see whether any of them ended up inside the hand.

Two grips were tried. The one where the ring sat deeper in the hand hid the keys, so the fingertip grip was chosen. The test also showed that the player has to pull the keys downward, because pulling them straight out would move the ring through a finger.

<img src="images/key-grip.webp" width="800" alt="Three close-up views of a hand holding a key ring between thumb and index finger.">

### Hair at different distances

Single strands look best up close but are too heavy for a whole street of people. The shopkeeper has three versions of the same hair: strands for close-ups, a lighter one for normal play and a very light one for far away. The lighter versions follow the original strands, so the outline stays close when they switch.

<img src="images/hair-versions.webp" width="700" alt="The shopkeeper's head from four sides in three rows. Each row uses a lighter version of the same curly grey hair.">

## My part

- I come up with the characters, their stories and how they should look.
- I work on the characters, and my co-developer works on the map and the Unreal Engine side.
- I choose the tools, combining open-source projects with helper scripts made for this game.
- I review every character part by part and decide when it is ready.

I do not sculpt these models by hand. My work is the idea, the direction, the process and the quality control.

## How AI is used, and how I check it

- **Concept images** come from an image model. The characters are written as fictional people.
- **Models and scripts** are mostly produced by AI agents. Claude builds a large part of the characters, and Codex corrects them and adds skeletons and animations.
- **A second look.** One agent's work is often reviewed by the other.
- **Measurements.** Scripts check height, skin and clothes passing through each other, and whether the face shapes still work after a change.
- **My eyes.** Numbers do not say whether a face looks natural, so nothing is accepted on measurements alone.

## Limitations

- The renders come from Blender. Materials and hair will look different in Unreal Engine, where the characters are still being tested.
- The story is still being written.
- Hair, cloth folds and skin are simpler than in the concept images.
- Aylin's hair still moves as one piece with the head, so it can pass into the shoulders when she looks up.

## Rights

The images on this page are shown for reference only. The characters, models and game are not licensed for reuse.
