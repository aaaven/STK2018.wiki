## Program Button States

### 1.Button States Analysis.
#### What will happen if you hold the button you programmed previously and what if you assign the button task to play music? What key points distinguish the button states?
* Attempts to test out first question will result in a failure, the music file wont even start to play/or say will keep attempting to play.
* What if to play music only at the very specific moment button state change to pressed from unpressed? or the moment button is released?
* The answer for second question now is clear: the moment button state changes.

### 2.Program Button States: Solution.
* Check states on current frame.
* Compare  current frame and previous frame states.
* Update states on previous frame.

### 3.Implementation.
```Processing
//check states on current frame
  if (mouseX > bx && mouseX < bx+w &&
    mouseY > by && mouseY < by+h) {//hover
    buttonColor = color(255, 0, 0);
    hover = true;
    if (mousePressed) {//click
      buttonColor = color(random(255), random(255), random(255));
      click = true;
    }
  } else {
    buttonColor = color(100);
    hover = false;
    click = false;
  }

  //compare  current frame and previous frame states
  if (!phover&&hover)println("hover on");
  if (!pclick&&click)println("click on");

  //update states on previous frame
  phover = hover;
  pclick = click;
```

### 4.Practice.
Implement previous analysis and solution with function programming and OOP.
