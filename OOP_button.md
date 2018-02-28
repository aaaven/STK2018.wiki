## Program a button:

### 1. How will you program a button?
#### Some tips to start:
* Draw the button

```Processing
//draw
fill(buttonColor);
rect(bx, by, w, h);
```
* Check the state:

```Processing
// hover
if (mouseX > bx && mouseX < bx+w &&
    mouseY > by && mouseY < by+h) {
    buttonColor = color(255, 0, 0);
  } else {
    buttonColor = color(100);
  }
```

```Processing
// click
if (mouseX > bx && mouseX < bx+w &&
    mouseY > by && mouseY < by+h) {//hover
    buttonColor = color(255, 0, 0);
    if(mousePressed){//click
         buttonColor = color(random(255), random(255), random(255));
    }
  } else {
    buttonColor = color(100);
  }
```

* Fill in the main frame:

```Processing
void setup(){
//run only once
}

void draw(){
//always loop
}
```
* Think about variables, scope of variables. 

#### What about other button shapes?
* For instance, a  circle shape button:

```Processing
//circle, check

  float distance = dist(x, y, mouseX, mouseY);
  if ( distance < size/2) { //mouse hover
    buttonColor = color(255, 0, 0);
    if (mousePressed) {
      buttonColor = color(random(255), random(255), random(255));
    }
  } else {
    buttonColor = color(100);
  }
```

### 2.What about program two or more button at one go?

* Of course, copy and paste always come in handy. Give it a try for 2 buttons.

```Processing
  fill(button1Color);
  ellipse(x1, y1, size1, size1);
  fill(button2Color);
  ellipse(x2, y2, size2, size2);

  float distance1 = dist(x1, y1, mouseX, mouseY);
  if ( distance1 < size1/2) { //mouse hover
    button1Color = color(255, 0, 0);
    if (mousePressed) {
      button1Color = color(random(255), random(255), random(255));
    }
  } else {
    button1Color = color(100);
  }
  float distance2 = dist(x2, y2, mouseX, mouseY);
  if ( distance2 < size2/2) { //mouse hover
    button2Color = color(255, 0, 0);
    if (mousePressed) {
      button2Color = color(random(255), random(255), random(255));
    }
  } else {
    button2Color = color(100);
  }
```

* What about ten or one hundred  buttons? That's when loop and function pops up.

```Processing
//function
int checkDistance(float _x, float _y, float _size) {
  int result = 0;
  float distance = dist(_x, _y, mouseX, mouseY);
  if ( distance < _size/2) { //mouse hover
    result = 1;
    if (mousePressed) {
      result = 2;
    }
  } else {
    result = 0;
  } 
  return result;
}
```

```Processing
  //call the function in draw() 
  
  //draw
  fill(button1Color);
  ellipse(x1, y1, size1, size1);
  
  //check
  int check = checkDistance(x1, y1, size1);
  switch(check) {
  case 0:
    button1Color = color(100);
    break;
  case 1:
    button1Color = color(255, 0, 0);
    break;
  case 2:
        button1Color = color(random(255),random(255),random(255));
    break;
  }
```
* And that might not seem easing the work,  but only for one button, try more:

```Processing
y = height/2;
btn_size = 100;

for (int x = btn_size/2; x < width; x+=btn_size) {
    println(x);
    int check = checkDistance(x, y, btn_size);
    switch(check) {
    case 0:
      buttonColor = color(x/10);
      break;
    case 1:
      buttonColor = color(255, 0, 0);
      break;
    case 2:
      buttonColor = color(random(255), random(255), random(255));
      break;
    }

    fill(buttonColor);
    ellipse(x, y, btn_size, btn_size);
  }
```

* Or two dimentional array for even more:

```Processing
  for (int y = btn_size/2; y < height; y += btn_size) {
    for (int x = btn_size/2; x < width; x += btn_size) {
		//check
		//draw
}
}
```

### 3.What about Object Oriented Programming?
* OOP "framework":

```Processing
Class Button{
//declare fields(variable)
float x,y,size;
//construction function
Button(float _x, float _y, float _size){
    x = _x;
    y = _y;
    size = _size;
}
//method a(function) eg. checkDistance()
void checkDistance(){
}
//method b(function) eg.drawButton() or display()
void display(){
}
//method c(function) eg.update()
void update(){
}
}
```
* Example for this case:

```Processing
class Button {
  float x, y, size;
  int result = 0;
  color buttonColor = color(100);
  Button(float _x, float _y, float _size) {
    x = _x;
    y = _y;
    size = _size;
  }
  void checkDistance() {
    float distance = dist(x, y, mouseX, mouseY);
    if ( distance < size/2) { //mouse hover
      result = 1;
      if (mousePressed) {
        result = 2;
      }
    } else {
      result = 0;
    }
  }
  void updateColor() {
    switch(result) {
    case 0:
      buttonColor = color(100);
      break;
    case 1:
      buttonColor = color(255, 0, 0);
      break;
    case 2:
      buttonColor = color(random(255), random(255), random(255));
      break;
    }
  }
  void display() {
    fill(buttonColor);
    ellipse(x, y, size, size);
  }
}
```

```Processing
// declare
Button button1, button2;
void setup() {
  size(400, 400);
  noStroke();
  //init
  button1 = new Button(width/2,height/3,100);
  button2 = new Button(width/2,2*height/3,50);
}
void draw() {
  background(100);
  //run btn1
  button1.checkDistance();
  button1.updateColor();
  button1.display();
  //run btn2
  button2.checkDistance();
  button2.updateColor();
  button2.display();
}
```
* Still quite messy, right? How to simplify it? (hint: functions can always be called in another!)

```Processing
//in button class
  void run(){
    check();
    update();
    display();
  }
```

```Processing
//in draw()
  button1.run();
  button2.run();
```

* One more tip: Use multiple taps to manage code.






  
