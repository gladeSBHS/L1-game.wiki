Im making a road crossing game.

you cant win the game you just keep surviving as long as you can you lose when you get hit by a enemy

the keys that are used are the arrow keys

ill need a player speed var, a enemy speed var and a wasd control function 

playerXpos
playerYpos
playerXspeed
playerYspeed
enemyXpos
enemyYpos 
enemySize
enemyXspeed 
enemyYspeed
PLAYER_SIZE
keypressed
colorRect()

Variables:
difficulty,pass,canvas,canvasContext,enemyCount,username,score,deaths,SIZE,playerXpos,playerYpos,playerXspeed,playerYspeed, rightKeyPressed,leftKeyPressed,upKeyPressed,downKeyPressed,enemies,starting.GameRun,ENEMY_SIZE,enemyYspeed,enemyXspeed,enemyXpos,enemyYpos

Constants:
LEFT_KEY,RIGHT_KEY,UP_KEY,DOWN_KEY

Arrays:
enemies

Functions: 
mainloop 
//runs game 60times per second
drawEnemies 
//forEach loop through enemies array and draw using colorRect function 
playerMove 
// if keypressed == true (eg left_key) 
Then change playerXpos by playerXspeed 
// same applies for vertrical movement by playerYpos and player Yspeed changes needed 
enemymove
// forEach loop through enemies array moving changing x and y pos // if enemy is out of right side of the canvas then move to the left side of the canvas
makeEnemys
// gets all enemy variables
// create enemy object that holds variables 
// push enemy object into enemies array 
colorRect
// draws rectangle gets x,y,w,h, color  
colorText 
// draws text gets msg, x, y, font, color
evaluation:
Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity.
Aesthetics = ensuring that the program looks simple and easy to understand in all cases.