
###### Hard code a button

*1.1.1.simple hover*

- ask a student to start the sketch

*1.1.2.simple-hover-variable*

- [simple-hover-Variable-01 on gist](https://gist.github.com/aaaven/7e46b8c842963d8d267bc9626c866804)
````Processing

//Aven,02/26/2017
//Interactive Installation
//New Media, WPP, SADA

color buttonColor = color(100);
int w = 100, h=50;

void setup() {
  size(400, 400);
  stroke(0);
  strokeWeight(1);
}

void draw() {
  background(100);
  fill(buttonColor);
  float bx = width*0.5 - w*0.5;
  float by = height*0.5-h*0.5;
  rect(bx, by, w, h);
  if (mouseX > bx && mouseX < bx+w &&
    mouseY > by && mouseY < by+h) {
    buttonColor = color(255, 0, 0);
  } else {
    buttonColor = color(100);
  }
}

````

- [simple-hover-Variable-02 on gist](https://gist.github.com/aaaven/ad3e6a9902befb1ab47be66df2959f61)

*1.1.3.simple-hover-circle-shape-botton*

- [simple-hover-circle-shape-botton on gist](https://gist.github.com/aaaven/9ca7b5e84e2579ce6bf9c5c1e1e804bd)

*1.1.4.simple-hover-multi-buttons*

- [simple-hover-multi-buttons on gist](https://gist.github.com/aaaven/7bcab680d4b60f5db502ce13f164b9ba)

*1.1.5.simple-hover-multi-buttons-function*

- [simple-hover-multi-buttons-function-01 on gist](https://gist.github.com/aaaven/db8a333c933a6c626c1ce66a724ff1ac)

- [simple-hover-multi-buttons-function-01 on gist](https://gist.github.com/aaaven/0c11d7fd0631fe4225c48b3d5ffe67ce)

*1.1.6.simple-hover-Object-Oriented-Programming*

- [simple-hover-Object-Oriented-Programming on gist](https://gist.github.com/aaaven/da0fdb65c6805fa638635fb60ae67434)

*1.1.7.buttons(tap-management)*

- [buttons(tap-management) on gist](https://gist.github.com/aaaven/dc190bc604a0c460f93f34424150a68e)
