# What is this?

This is a game that I'm developing from scratch using C++ and OpenGL. The idea behind this is similar to my submission to the 2022 GDP GameJam submission mainly because I felt it had much more potential that went unexplored. I also wanted to change some core ideas about the engine to make it more scalable and easier to develop my game on.

This is a personal project. Therefore, I'm the only person working on it. So, I wanted to make something that is doable but still provided a challenging experience for myself.


# Why am I making this?

The main purpose is for me to learn/improve aspects of game development as I go (including graphics, animation, AI, UI, level loading and whatever else I decide to add), so I decided to take a lot of inspiration of something that already exists since reinventing the wheel isn't my goal. Why Pokémon? Well, I have a lot of reasons to have chosen this as the type of game I'm trying to make, but the main reason is because I really like the franchise, especially the Nintendo DS era of games (Gen 4 & 5). But also because there are a ton of resources and tools online to help someone who can only draw stick figures with assets and map creation with tilesets. Another reason is because this allows to me to take some creative liberties with the game and change some things that I think would prove beneficial to the overall enjoyment of the game.


# How does it work so far?

I use a software called Pokémon DS Map Studio (DPSMAP) to create the maps used in engine. PDSMAP is responsible for generating the 3D model for the map using the provided tileset where each tile has its own simple 3D model and textures and a .pdsmap file that gives information about every tile in the map like its height and what tile it is. In engine, the 3D model is loaded and the .pdsmap is read so the collision for entities are applied properly.


**DISCLAIMER**: I'm not the owner of any assets or intellectual property used in this project. I will never attempt to make monetary profits with this project. The source code will always be publicly available and proper documentation will be added in the future.

