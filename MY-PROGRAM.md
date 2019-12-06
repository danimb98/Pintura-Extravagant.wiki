# function setup() {

## Mi programa
Dins de la configuració "function setup" inicialitzem un "Create Canvas de 720x400", després un "background de 255" que això fa que el fons del quadrat sigui blanc. També poso un "strokeWeight de 2", això es el gruix de la línea del quadrat. I per finalitzar un "ColorMode tipus (HSB)". 

`createCanvas(720, 400);`

`background(255);`

`strokeWeight(2);`

`colorMode(HSB);`

# function draw() {

Dins del "function draw" hi ha un "if" i un "else", quan "if" esta apretat, fa un "stroke de (255)" i un "else" si no esta apretat fa un "noStroke".
 
`if (mouseIsPressed) {`

`stroke(255);`

`}`

`else {`

`noStroke();`

`}`

`rect(mouseX - 20, mouseY, 50,50);` 

`rect(mouseX - 20, mouseY, 50,50);`

`fill(mouseX - 20, mouseY, mouseX + 20, mouseY);`

`print(mouseX, mouseY);`

`}`







