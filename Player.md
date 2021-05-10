# Welcome to the Player Class
The best way to think of the player in this game is as an un-enforced class. I say un-enforced due to the fact that each of these files generally act as classes. However, you don't always need setters and getters (The privacy of variables don't really exist).

I'm going to explain these from the top down. Essentially the first file I explain will be the highest parent class etc and so on. 
## Player
Welcome to the highest parent of this class. This class will act as exactly what it sounds like .
### What's called inside of it
- Organism
- Cell (Sprite)
### What it generally contains
- position of the player
- cell textures
- eating

## Organism
### What it generally contains
- biological processes (reproduction, etc.)
- This contains the actual process of the meiosis and mitosis
- This also contains the scroll container for the Chromosome Pairs
## Chromosome Pairs
This is the two streams you see in the Card Table. 
Each stream really is a chromosome. which is a string of genes essentially.
### What it generally does
- you can add and subtract chromosomes from your pair. 
- do chromosome operations

