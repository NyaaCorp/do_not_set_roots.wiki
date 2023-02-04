# Formal elements

Here are listed all the details about formal elements

## Players

- Single player

V2: add mode

- 2 players
  - Coop
  - Race (who finish first)

## Objective

- Rescue: reach an healty place to make roots
- Escape: Do not set roots (keep moving or you'll become a tree in an unhealty environment and it's game over)

## Procedures

- Movement: arrows or sticks to move left or right
- Jump: press button "A" to jump
- Break the roots: Push Triggers repeatedly and alternately

V2:
- Shoot: Use button "B" to shoot leaves/flower/fruits
- Swap weapon: Use button "Y" to change weapon

## Rules

- If the player is not moving "enough" you start to make roots
- There is a delay in the movement system that depends on how many roots the character has set.
  - Making roots is a 3 step process (that starts when the player is not moving on a dirt ground):
    0. No roots (0%-10%): the player is moving
    1. Initial formation (10-50%): The player movement is delayed
    2. Mid formation (51%-99%): The player must break the roots before to be able to move again
    3. Final formation (100%): Game over, you set the roots and you die in that position
- The player take damage when touched by obstacles
- Bad game over: When the player is damaged it is destroyed (bad game over)
- Good game over: When the player reaches 100% roots in a "bad spot" (= dirt without weed, flowers, trees etc) the plants will die because of lack of nutriments
  - When the player dies in a good game over the dead position is saved and the tree became a broken trees that can be used as platform to reach higher places in the map


## Resources

- Stamina for break roots

V2.0.0

Ammo:
- Leaves to shoot enemies
- Flowers to shoot enemies
- Fruits to destroy walls

Ammo can be recharged using water that can be accessed setting some roots

## Conflits

### Obstacles

- Saws
- Spykes
- Walls
- Indigenous people -> with flowers
- Breakable boxes -> with fruits

