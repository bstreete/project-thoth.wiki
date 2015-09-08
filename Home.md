## What is Project-Thoth
It is an automated terrain feature detection system that will analyze images to identify potential sampling locations for the [Osiris-REx Mission](http://www.asteroidmission.org/). The software will need to find areas without large boulders that could be potential sampling locations as the craft approaches Bennu. Once the craft is in a close orbit, the software will need to find safe sampling locations that do not have any rocks or potential debris.

The current plan is to develop C++ applications that will use existing computer vision libraries like [Open CV](http://opencv.org/) and [Texture Cam](https://github.com/davidraythompson/texturecam​). Each application will use a different image manipulation algorithm so that we can compare the results and decide if we need to combine different technologies and the appropriate order. 

The current goal is to release a product that can read in a directory of images, manipulate the images as appropriate, and generate a sorted list with the images that have the most available sampling locations listed first.

### Project Members

Courtney Akin

Carina Johnson

Justin Odle

Brayden Streeter
