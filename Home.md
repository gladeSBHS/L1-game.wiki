Im making a road crossing game.

you cant win the game you just keep surviving as long as you can you lose when you get hit by a enemy

the keys that are used are the arrow keys

ill need a player speed var, a enemy speed var and a wasd control function 

playerXpos = num
playerYpos = num
playerXspeed
playerYspeed
enemyXpos
enemyYpos 
enemySize
enemyXspeed 
enemyYspeed
PLAYER_SIZE
if keypressed == true
colorRect()




Variables:   
death SIZE playerXpos playerYpos playerXspeed playerYspeed 
rightKeyPressed leftKeyPressed upKeyPressed downKeyPressed
enemies 

Array  

Enemies (hold multiple objects for enemy info) 

 

Object  

enemy 

Enemy variables 

 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed enemy

 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 



 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 

  

drawEnemies 

//forEach loop through enemies array and draw using colorRect function 

 

moveEnemies  

//forEach loop through enemies array moving changing x and y pos 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 

 

 

colorRect 

// draws rectangle gets x,y,w,h, color  