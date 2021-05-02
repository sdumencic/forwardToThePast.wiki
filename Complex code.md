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
