Js files  
player

invader

playerBullet

invaderBullet

Player(src,x,y,w,h,xSpeed,ySpeed) 

 

Draw() 

//drawImg 

 

Move() 

//if keypressed move x,y 

//if touching edge stop moving 

 

Enemy(x,y,w,h,c,xSpeed,ySpeed) 
var e = new Enemy(enemyImg,eXpos, eYpos, eSize, eSize, eSpeed, eSpeed); //draws enemies

enemies.push(e);
}

 

Draw() 

// colorRect (x,y,w,h,c) 
 

Variables  

playerXpos, playerYpos, playerSize(Const) 

playerXspeed, playerYspeed 

 

gameRun = true // this is for running game and game over 

 

Array  

Enemies (old muliple objects for enemy info) 

 

Object  

enemy 


Enemy variables 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed 

 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// player.draw() 

// player.move() 
if (bullets.length > 0) { // runs player bullets movement and code when one is spawned
bullets.forEach(function(playerB, i) {
playerB.draw();
playerB.move();

 

// if bullets array has a bullet in it  

//bullet.draw() 

 

// if gameRun is false then display endgame score and username 
function winOrLose() { // shows either lose or win screen with score and players name
            if (win == true) {
                canvasContext.fillStyle = 'white';
                canvasContext.font = '25pt Calibri';
                canvasContext.fillText('You win!!!', 150, canvas.height / 2 - 40);
                 canvasContext.fillText('You scored ' + score + ' points, ' + username, 50, canvas.height / 2);
            } else {
                canvasContext.fillStyle = 'white';
                canvasContext.font = '25pt Calibri';
                canvasContext.fillText('You lose',  150, canvas.height / 2- 40);
                canvasContext.fillText('You scored ' + score + ' points, ' + username, 50, canvas.height / 2 );
            }
        }

 

KeyPressed (evt) 

// if directionPressed = true 
 function keyPressed(evt) { //detects if keys have been pressed 
            if (evt.keyCode == LEFT_KEY) {
                leftKeyPressed = true;
            }

            if (evt.keyCode == RIGHT_KEY) {
                rightKeyPressed = true;
            }

// spacePressed run bulletMake() 
 if (evt.keyCode == SPACE_KEY) {
                spaceKeyPressed = true;
            }

 

keyReleased(evt) 

// directionPressed = false 
function keyReleased(evt) { //detects if keys have beeen released
            if (evt.keyCode == LEFT_KEY) {
                leftKeyPressed = false;
            }
            if (evt.keyCode == RIGHT_KEY) {
                rightKeyPressed = false;
            }

 // spacePressed stop running bulletMake() 
if (evt.keyCode == SPACE_KEY) {
                spaceKeyPressed = false;
            }

bulletMake 

//vars for bullet x,y,w,h,ySpeed 
        var bullets = [];
        var pBulletXpos = 0;
        var pBulletYpos = 435;
        var eBulletXpos = 0;
        var eBulletYpos = 0;
        var bulletSpeed = 15;
        var bulletWidth = 5;
        var bulletHeight = 15;

 

// bullet object = { x,y,w,h,ySpeed } 

 

bulletsArray.push(bulletObject) 

 

 

colorRect 

// draws rectangle gets x,y,w,h, color  
function colorRect(x, y, w, h, c) { //main color rect
            canvasContext.fillStyle = c;
            canvasContext.fillRect(x, y, w, h);
        }

