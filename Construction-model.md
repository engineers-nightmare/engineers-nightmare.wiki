Unlike many other voxel/block-world games, Engineer's Nightmare doesn't treat full blocks as an indivisible unit.

The block model is built up in several layers:

* Framing -- provides structure to the block. Currently there is only one frame shape, but it is planned to allow half-block frames, slopes, corners, etc.

* Surfaces -- each surface of a frame can either be left open, or be covered with a variety of materials. Different materials have various properties - some are air-permeable, some are light-permeable, etc.

* Entities -- all of the active components of the ship are mounted on surfaces. This includes things as simple as light fixtures, through to engine components. Some entities consume an entire block of space, others merely consume some of the space on a surface.