# Code chunks that needed more attention

# Snake

## Function for drawing gameplay

```c
    /**
     *
     * @param canvas
     *
     * Draws elements on the canvas.
     */

    @Override
    public void draw(Canvas canvas) {
        super.draw(canvas);
        canvas.drawColor(0x237500);
        for(int i = 0; i < grassList.size(); ++i) {
            canvas.drawBitmap(grassList.get(i).getBm(), grassList.get(i).getX(), grassList.get(i).getY(), null);
        }

        if(isPlaying){
            snake.update();
            
            /* If the snake hits the wall - game over */
            if(snake.getListPartSnake().get(0).getX() < this.grassList.get(0).getX()
                    || snake.getListPartSnake().get(0).getY() < this.grassList.get(0).getY()
                    || snake.getListPartSnake().get(0).getY() + sizeOfMap > this.grassList.get(this.grassList.size() - 1).getY() + sizeOfMap
                    || snake.getListPartSnake().get(0).getX() + sizeOfMap > this.grassList.get(this.grassList.size() - 1).getX() + sizeOfMap){
                gameOver();
            }

            /* If the snake hits itself */
            for (int i = 1; i < snake.getListPartSnake().size(); i++){
                if (snake.getListPartSnake().get(0).getBody().intersect(snake.getListPartSnake().get(i).getBody())){
                    gameOver();
                }
            }
        }

        snake.drawSnake(canvas);
        food1.draw(canvas);
        food2.draw(canvas);
        food3.draw(canvas);

        /* If the snake eats, play sound, draw a new food, increase score*/
        if(snake.getListPartSnake().get(0).getBody().intersect(food1.getRectangle())) {
            if(loadedSound){
                int streamId = this.soundPool.play(this.soundEat, (float)0.5, (float)0.5, 1, 0, 1f);
            }
            randomFood();
            food1.reset(grassList.get(randomFood()[0]).getX(), grassList.get(randomFood()[1]).getY());
            snake.addPart();
            score++;
            SnakeMain.txt_score.setText(score+"");
        } else if(snake.getListPartSnake().get(0).getBody().intersect(food2.getRectangle())) {
            if(loadedSound){
                int streamId = this.soundPool.play(this.soundEat, (float)0.5, (float)0.5, 1, 0, 1f);
            }
            randomFood();
            food2.reset(grassList.get(randomFood()[0]).getX(), grassList.get(randomFood()[1]).getY());
            snake.addPart();
            score++;
            SnakeMain.txt_score.setText(score+"");
        } else if(snake.getListPartSnake().get(0).getBody().intersect(food3.getRectangle())) {
            if(loadedSound){
                int streamId = this.soundPool.play(this.soundEat, (float)0.5, (float)0.5, 1, 0, 1f);
            }
            randomFood();
            food3.reset(grassList.get(randomFood()[0]).getX(), grassList.get(randomFood()[1]).getY());
            snake.addPart();
            score++;
            SnakeMain.txt_score.setText(score+"");
        }

        if(score > bestScore){
            bestScore = score;
            SharedPreferences sp = context.getSharedPreferences("gamesetting", Context.MODE_PRIVATE);
            SharedPreferences.Editor editor = sp.edit();
            editor.putInt("bestscore", bestScore);
            editor.apply();
            SnakeMain.txt_best_score.setText(bestScore+"");
        }

        handler.postDelayed(runnable, 100);
    }
```

# Breakout

## IF conditions for checking if the ball made contact with the paddle

```c
	/*
        4 hit conditions:
            1) The ball's right edge overlaps with the paddle's left edge
            2) The ball's left edge overlaps with the paddle's right edge
            3) The ball's bottom edge overlaps with the paddle's top edge
            4) The ball is not below the paddle
        */
        if (((ballX + ball.getWidth()) >= paddleX)
        && (ballX <= paddleX + paddle.getWidth())
        && (ballY + ball.getHeight() >= paddleY)
        && (ballY + ball.getHeight() <= paddleY + paddle.getHeight())) {
            if(mpHit != null && audioState) {
                mpHit.start();
            }
            breakoutvelocity.setX(breakoutvelocity.getX() + 5); //increase speed
            breakoutvelocity.setY(breakoutvelocity.getY() * -1); //change direction
            points++;
        }
```

## Ball bouncing off the brick
For a graphic representation of the idea - follow the link below:
https://i.ibb.co/XVbfJVN/WINWORD-c-Lv4-MBNRP6.png

The red lines represent how the bounce is calculated in those squares.
For example - if the center of the ball is in the lower-left part of the 1B square, the ball hit the LEFT of the brick
Whereas if the center of the ball is in the upper-right part of the 1B square, the ball hit the TOP of the brick

Case 1) The center of the ball is above the brick.
This can mean that:
a) The center of the ball is directly above the brick
b) The center of the ball is above the brick, but to the left of the left edge of the brick
c) The center of the ball is above the brick, but to the right of the right edge of the brick

Case 2) The center of the ball is below the brick.
This can mean that:
a) The center of the ball is directly below the brick
b) The center of the ball is below the brick, but to the left of the left edge of the brick
c) The center of the ball is below the brick, but to the right of the right edge of the brick

Case 3) The center of the ball is:
a) directly to the left of the left edge of the brick
b) directly to the right of the right edge of the brick

```c
	if (top == 1) { //Case 1
		if (right == 0 && left == 0) { //1.a)
			if (HitFromSide != 1) {
				breakoutvelocity.setY(breakoutvelocity.getY() * -1);
                                HitFromSide = 1;
			}
		} else if (left == 1) { //1.b)
			if (bricks[i].getTop() - ballCenterY >= bricks[i].getLeft() - ballCenterX) { //it's more top than left
                                if (HitFromSide != 1) {
                                    breakoutvelocity.setY(breakoutvelocity.getY() * -1);
                                    HitFromSide = 1;
                                }
			} else { //it's more left than top
                                if (HitFromSide != 4) {
                                    breakoutvelocity.setX(breakoutvelocity.getX() * -1);
                                    HitFromSide = 4;
                                }
                        }
		} else { //1.c)
                	if (bricks[i].getTop() - ballCenterY >= ballCenterX - bricks[i].getRight()) { //it's more top than right
                        	if (HitFromSide != 1) {
                                    breakoutvelocity.setY(breakoutvelocity.getY() * -1);
                                    HitFromSide = 1;
                                }
			} else { //it's more right than top
                                if (HitFromSide != 2) {
                                    breakoutvelocity.setX(breakoutvelocity.getX() * -1);
                                    HitFromSide = 2;
                                }
                        }
		}
	} else if (bottom == 1) { //Case 2
		if (right == 0 && left == 0) { //2.a)
			if (HitFromSide != 3) {
				breakoutvelocity.setY(breakoutvelocity.getY() * -1);
				HitFromSide = 3;
			}
		} else if (left == 1) { //2.b)
                            if (ballCenterY - bricks[i].getBottom() >= bricks[i].getLeft() - ballCenterX) { //it's more bottom than left
                                if (HitFromSide != 3) {
                                    breakoutvelocity.setY(breakoutvelocity.getY() * -1);
                                    HitFromSide = 3;
                                }
                            } else { //it's more left than bottom
                                if (HitFromSide != 4) {
                                    breakoutvelocity.setX(breakoutvelocity.getX() * -1);
                                    HitFromSide = 4;
                                }
                            }
		} else { //2.c)
			if (ballCenterY - bricks[i].getBottom() >= ballCenterX - bricks[i].getRight()) { //it's more bottom than right
                                if (HitFromSide != 3) {
                                    breakoutvelocity.setY(breakoutvelocity.getY() * -1);
                                    HitFromSide = 3;
                                }
			} else { //it's more right than top
				if (HitFromSide != 2) {
                                    breakoutvelocity.setX(breakoutvelocity.getX() * -1);
                                    HitFromSide = 2;
                                }
                        }
		}
	} else { //Case 3
		if (left == 1) {
			if (HitFromSide != 4) {
				breakoutvelocity.setX(breakoutvelocity.getX() * -1);
                                HitFromSide = 4;
                        }
		} else if (right == 1) {
			if (HitFromSide != 2) {
				breakoutvelocity.setX(breakoutvelocity.getX() * -1);
				HitFromSide = 2;
			}
		}
	}
```


# Space Invaders

## Function for updating coordinates and status of all game objects.

```c
    /**
     * Update() updates screen context and coordinates of all objects
     * after every game action.
     */
    private void update() {
        boolean bumped = false;

        lost = false;

        // Update spaceship coordinates
        spaceShip.update(fps);

        for (int i = 0; i < killed; i++) {
            // Update invaders army and draw all the visible invaders.
            if (invaders[i].getVisibility()) {
                invaders[i].update(fps);

                if (invaders[i].shootTheTarget(spaceShip.getX(),
                        spaceShip.getLength())) {

                    if (invadersBullets[nextBullet].shoot(invaders[i].getX() + invaders[i].getLength() / 2, invaders[i].getY(), laser.DOWN)) {
                        nextBullet++;

                        if (nextBullet == maxInvaderBullets) {
                            nextBullet = 0;
                        }
                    }
                }

                // Turn the army in the other direction
                if (invaders[i].getX() > screenX - invaders[i].getLength()
                        || invaders[i].getX() < 0) {
                    bumped = true;
                }
            }
        }

        // Update laser position
        if (laser.getStatus()) {
            laser.update(fps);
        }

        // Update bullet position
        for (int i = 0; i < invadersBullets.length; i++) {
            if (invadersBullets[i].getStatus()) {
                invadersBullets[i].update(fps);
            }
        }


        if (bumped) {
            for (int i = 0; i < killed; i++) {
                invaders[i].Swap();

            }
        }

        if (laser.getRange() < 0) {
            laser.setInactive();
        }

        for (int i = 0; i < invadersBullets.length; i++) {
            if (invadersBullets[i].getRange() > screenY) {
                invadersBullets[i].setInactive();
            }
        }

        // Check if the laser managed to shoot the invader.
        if (laser.getStatus()) {
            for (int i = 0; i < killed; i++) {
                if (invaders[i].getVisibility()) {
                    if (RectF.intersects(laser.getRect(), invaders[i].getRect())) {
                        invaders[i].setInvisible();

                        // Shoot and pause
                        laser.setInactive();

                        score = score + 10;

                        if (score == killed * 10) {
                            // Player has won the game, get back to start view.
                            if (sound) {
                                MediaPlayer endSound = MediaPlayer.create(context, R.raw.space_invaders_end);
                                endSound.start();
                            }
                            gameOver();
                        }
                    }
                }
            }
        }

        // Check if the bullets destroyed the bricks.
        for (int i = 0; i < invadersBullets.length; i++) {
            if (invadersBullets[i].getStatus()) {
                for (int j = 0; j < remainingBricks; j++) {
                    if (defence[j].getVisibility()) {
                        if (RectF.intersects(invadersBullets[i].getRect(), defence[j].getRect())) {
                            invadersBullets[i].setInactive();
                            defence[j].setInvisible();
                        }
                    }
                }
            }
        }

        if (laser.getStatus()) {
            for (int i = 0; i < remainingBricks; i++) {
                if (defence[i].getVisibility()) {

                    // Laser has been fired at the spaceship defence wall.
                    if (RectF.intersects(laser.getRect(), defence[i].getRect())) {
                        laser.setInactive();
                        defence[i].setInvisible();
                    }
                }
            }
        }

        for (int i = 0; i < invadersBullets.length; i++) {
            if (invadersBullets[i].getStatus()) {

                // Check if the bullets shot the ship.
                if (RectF.intersects(spaceShip.getRect(), invadersBullets[i].getRect())) {
                    invadersBullets[i].setInactive();
                    lives--;

                    if (lives == 0) {
                        if (sound) {
                            MediaPlayer endSound = MediaPlayer.create(context, R.raw.space_invaders_end);
                            endSound.start();
                        }
                        gameOver();
                    }
                }
            }
        }


        for (int i = 0; i < killed; i++) {
            for (int j = 0; j < remainingBricks; j++) {
                if (invaders[i].getVisibility() && defence[i].getVisibility()) {

                    // Army reached the brick wall.
                    // Game is lost.
                    if (RectF.intersects(defence[j].getRect(), invaders[i].getRect())) {
                        invadersBullets[i].setInactive();
                        if (sound) {
                            MediaPlayer endSound = MediaPlayer.create(context, R.raw.space_invaders_end);
                            endSound.start();
                        }
                        gameOver();
                    }
                }
            }
        }
    }
```
# Pong

## Angle of the bounce from paddle

In following chunk of code it is shown how we have dealt with bouncing and different angles of the ball. 

In first "if" statement it is checked whether the ball "touched" the paddle. If it did we can calculate at what angle it came onto a paddle. It is done so by checking how far from from the center of the paddle it is. 

Most left position will give us a value of 0, most right a value of 1. Any other value gives a number ranging from 0 to 1 which is then compared and a ball is given new movement speeds in both axis.

```c
 if (ball.y + ball.height > paddle.y && ball.x + ball.width > paddle.x && ball.x < paddle.x + paddle.width && ball.y < screenY - ball.height) {
            startMp4();

            float Vkut = (ball.x + ball.width / 2) - paddle.x;
            float kut = Vkut / paddle.width;
            System.out.println(Vkut + " " + kut);
            if (kut < 0.2) {
                ball.speedX = -15;
                ball.speedY = -15;
            } else if (kut < 0.4 && kut >= 0.2) {
                ball.speedX = -10;
                ball.speedY = -20;
            } else if (kut < 0.6 && kut >= 0.4) {
                if (kut > 0.5) {
                    ball.speedX = -4;
                } else {
                    ball.speedX = 4;
                }

                ball.speedY = -26;
            } else if (kut < 0.8 && kut >= 0.6) {
                ball.speedX = 10;
                ball.speedY = -20;
            } else if (kut >= 0.8) {
                ball.speedX = 15;
                ball.speedY = -15;
            }
        }
```
## Trail
Trail after the ball is being made as new instances of balls.

There are 8 objects of balls that make up the balls trail.

In the following chunk of code it is shown how they appear and once they are small enough reappear one after another.

ShadowBall.quartet is a static integer variable that is used for timing the appearance of each subsequent part of the trail(ShadowBall), adding more dynamic parts to the game.

```c
if(ShadowBall.quartet >= 0){
            shadowBall1.fade(ball);
            if(ShadowBall.quartet==0 && shadowBall1.height <= ball.height / 1.2){
                ShadowBall.quartet++;
            }
        }
        if(ShadowBall.quartet >= 1){
            shadowBall2.fade(ball);
            if(ShadowBall.quartet==1 && shadowBall2.height <= ball.height / 1.2){
                ShadowBall.quartet++;
            }
        }
        if(ShadowBall.quartet >= 2){
            shadowBall3.fade(ball);
            if(ShadowBall.quartet==2 && shadowBall3.height <= ball.height / 1.2){
                ShadowBall.quartet++;
            }
        }
        if(ShadowBall.quartet >= 3){
            shadowBall4.fade(ball);
            if(ShadowBall.quartet==3 && shadowBall4.height <= ball.height / 1.2){
                ShadowBall.quartet++;
            }
        }
        if(ShadowBall.quartet >= 4){
            shadowBall5.fade(ball);
            if(ShadowBall.quartet==4 && shadowBall5.height <= ball.height / 1.2){
                ShadowBall.quartet++;
            }
        }
        if(ShadowBall.quartet >= 5){
            shadowBall6.fade(ball);
            if(ShadowBall.quartet==5 && shadowBall6.height <= ball.height / 1.2){
                ShadowBall.quartet++;
            }
        }
        if(ShadowBall.quartet >= 6){
            shadowBall7.fade(ball);
            if(ShadowBall.quartet==6 && shadowBall7.height <= ball.height / 1.2){
                ShadowBall.quartet++;
            }
        }
        if(ShadowBall.quartet >= 7){
            shadowBall8.fade(ball);
            if(ShadowBall.quartet==7 && shadowBall8.height <= ball.height / 1.2){
                ShadowBall.quartet++;
            }
        }
```
Function fade inside ShadowBall class:

```c
public void fade(Ball ball) {
        if (this.isVisible == false) {
            this.y = ball.y;
            this.x = ball.x;
            this.isVisible = true;
            this.width = ball.width;
            this.height = ball.height;
            this.ball = Bitmap.createScaledBitmap(ball.ball, (int) (ball.width / 1.2), (int) (ball.height / 1.2), false);
        } else {

            if (this.width <= 12 || this.width <= 12) {
                x = 2000;
                y = 2000;
                this.isVisible = false;
            } else {
                height /= 1.1;
                width /= 1.1;
                x += 1;
                y += 1;
                this.ball = Bitmap.createScaledBitmap(ball.ball, width, height, false);
            }
        }

    }
```

#Tetris

##Super rotation system (SRS)
Super Rotation System, or SRS is the current Tetris Guideline standard for how tetrominoes behave. SRS represents where and how tetrominoes spawn, how they rotate, and what wall kicks they may perform. 
This function tests for one of the 28 options of SRS, for each move and each piece, rotating them in a possible (legal) way by translating their points.

```c
public void SRS(Point a, Point b, Point c, Point d) {
        rotationEffortTries++;
        try {
            if (tetrisBoardLock[a.x][a.y] || tetrisBoardLock[b.x][b.y] || tetrisBoardLock[c.x][c.y] || tetrisBoardLock[d.x][d.y]) {
                tetrisBoard[500][500] = true;
            } else {
                tetrisBoard[a.x][a.y] = true;
                tetrisBoard[b.x][b.y] = true;
                tetrisBoard[c.x][c.y] = true;
                tetrisBoard[d.x][d.y] = true;
                tetrisBoardColor[a.x][a.y] = random;
                tetrisBoardColor[b.x][b.y] = random;
                tetrisBoardColor[c.x][c.y] = random;
                tetrisBoardColor[d.x][d.y] = random;
            }
            ghostPiece();
            showBoard();
            rotationEffortTries = 0;
            return;
        } catch (Exception cannotRotate) {

            if (rotationType == 0) {
                SRS(Rotation.pp1, Rotation.pp2, Rotation.pp3, Rotation.pp4);
                if (rotationRight) {
                    rotation.rotateAmount -= 1;
                    if (rotation.rotateAmount <= -1) {
                        rotation.rotateAmount += 4;
                    }
                } else {
                    rotation.rotateAmount += 1;
                    if (rotation.rotateAmount >= 4) {
                        rotation.rotateAmount -= 4;
                    }
                }
            } else {
                copyPoints();
                if (rotationType == 2) {
                    if (rotationEffortTries == 1) {
                        if (rotationRight) {
                            translatePoints(-1, 0);
                        } else {
                            translatePoints(1, 0);
                        }
                        SRS(pc1, pc2, pc3, pc4);
                    } else if (rotationEffortTries == 2) {
                        if (!rotationRight) {
                            translatePoints(1, 0);
                        } else {
                            translatePoints(-1, 0);
                        }
                        SRS(pc1, pc2, pc3, pc4);
                    }...
                } else {
                    if (rotationEffortTries >= 5) {
                        SRS(Rotation.pp1, Rotation.pp2, Rotation.pp3, Rotation.pp4);
                    } else {
                        int rotationAmount;
                        if (rotationRight) {
                            rotationAmount = rotation.rotateAmount - 1;
                            if (rotationAmount == -1) {
                                rotationAmount += 4;
                            }
                        } else {
                            rotationAmount = rotation.rotateAmount + 1;
                            if (rotationAmount == 4) {
                                rotationAmount -= 4;
                            }
                        }
                        if (random != 4) {
                            if (rotationAmount == 0) {
                                if (rotationRight) {
                                    if (rotationEffortTries == 1) {
                                        translatePoints(-1, 0);
                                    } else if (rotationEffortTries == 2) {
                                        translatePoints(-1, 1);
                                    } else if (rotationEffortTries == 3) {
                                        translatePoints(0, -2);
                                    } else {
                                        translatePoints(-1, -2);
                                    }
                                } else {
                                    if (rotationEffortTries == 1) {
                                        translatePoints(1, 0);
                                    } else if (rotationEffortTries == 2) {
                                        translatePoints(1, 1);
                                    } else if (rotationEffortTries == 3) {
                                        translatePoints(0, -2);
                                    } else {
                                        translatePoints(1, -2);
                                    }
                                }
                            } else if (rotationAmount == 1) {
                                if (rotationEffortTries == 1) {
                                    translatePoints(1, 0);
                                } else if (rotationEffortTries == 2) {
                                    translatePoints(1, -1);
                                } else if (rotationEffortTries == 3) {
                                    translatePoints(0, 2);
                                } else {
                                    translatePoints(1, 2);
                                }
                            } else if (rotationAmount == 2) {
                                if (rotationRight) {
                                    if (rotationEffortTries == 1) {
                                        translatePoints(1, 0);
                                    } else if (rotationEffortTries == 2) {
                                        translatePoints(1, 1);
                                    } else if (rotationEffortTries == 3) {
                                        translatePoints(0, -2);
                                    } else {
                                        translatePoints(1, -2);
                                    }
                                } else {
                                    if (rotationEffortTries == 1) {
                                        translatePoints(-1, 0);
                                    } else if (rotationEffortTries == 2) {
                                        translatePoints(-1, 1);
                                    } else if (rotationEffortTries == 3) {
                                        translatePoints(0, -2);
                                    } else {
                                        translatePoints(-1, -2);
                                    }
                                }
                            } else {
                                if (rotationEffortTries == 1) {
                                    translatePoints(-1, 0);
                                } else if (rotationEffortTries == 2) {
                                    translatePoints(-1, -1);
                                } else if (rotationEffortTries == 3) {
                                    translatePoints(0, 2);
                                } else {
                                    translatePoints(-1, 2);
                                }
                            }...
```