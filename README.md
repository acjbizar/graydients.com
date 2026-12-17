# [Graydients](https://graydients.com/)

Interactive Internet artwork. Click or tap for more gray.

![Screenshot.](https://netplasticism.com/images/screenshot-1024x768-490.jpg)

## Implementation

The artwork is self-contained in `www/index.html`. A native shuffle button generates a new gradient on load and on each mouse click, tap or keyboard activation. No separate touch handler, external icon stylesheet or runtime library is required.

Each stop is sampled uniformly from the 256 neutral grays (`#000000` through `#FFFFFF`); two and three stops are equally likely. Radial gradients retain their original 50% probability, with horizontal and vertical linear gradients each at 25%. A static gray radial gradient remains without JavaScript; older browsers can use prefixed gradient syntax or a solid random gray. Retired Universal Analytics tracking has been removed without replacement.
