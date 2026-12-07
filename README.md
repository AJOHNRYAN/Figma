# Ex09 Event Registration Web Application
## Date:07-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
image-1

index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="sec-logo" src="img/sec-logo-01as-1.png" />
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper" >USERNAME:</div>
<div class="text-wrapper-2" >PASSWORD:</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >LOGIN</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css

.iphone-pro-max {
  background-color: #fb0075;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.iphone-pro-max .sec-logo {
  position: absolute;
  top: 44px;
  left: 2px;
  width: 423px;
  height: 85px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.iphone-pro-max .rectangle {
  position: absolute;
  top: 237px;
  left: 69px;
  width: 356px;
  height: 625px;
  background-color: #d9d9d9;
}

.iphone-pro-max .div {
  position: absolute;
  top: 389px;
  left: 112px;
  width: 271px;
  height: 91px;
  background-color: #f1eeee;
}

.iphone-pro-max .rectangle-2 {
  position: absolute;
  top: 611px;
  left: 110px;
  width: 273px;
  height: 83px;
  background-color: #f7f1f1;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 286px;
  left: 114px;
  width: 204px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 518px;
  left: 124px;
  width: 259px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-3 {
  position: absolute;
  top: 756px;
  left: 248px;
  width: 156px;
  height: 52px;
  background-color: #fdfdfd;
}

.iphone-pro-max .text-wrapper-3 {
  position: absolute;
  top: 759px;
  left: 269px;
  width: 135px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

image-2

index.html



    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="sport" src="img/sport-1.png" />
<p class="sports-fiesta-sports" >Sports Fiesta<br/>Sports Carnival<br/>Athletic Meet<br/>Champions Day<br/>Victory Fest<br/>Sports Mania<br/>Game On<br/>Power Play<br/>Ultimate Challenge<br/>Champions League</p>
<div class="text-wrapper" >SPORTS DAY EVENTS</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css

.iphone-pro-max {
  background-color: #ffffff;
  overflow: hidden;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.iphone-pro-max .sport {
  position: absolute;
  top: 0;
  left: 0;
  width: 440px;
  height: 956px;
  aspect-ratio: 0.63;
}

.iphone-pro-max .sports-fiesta-sports {
  position: absolute;
  top: 329px;
  left: 34px;
  width: 483px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #151414;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 109px;
  left: 54px;
  width: 372px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}


image-3

index.html



    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="bg" src="img/bg-1.png" />
<img class="REG" src="img/REG-1.png" />
<div class="rectangle" ></div>
<div class="div" ></div>
<img class="img" src="img/rectangle-2.svg" />
<div class="rectangle-2" ></div>
<img class="rectangle-3" src="img/rectangle-4.svg" />
<img class="rectangle-4" src="img/rectangle-5.svg" />
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="text-wrapper" >FULL NAME</div>
<div class="text-wrapper-2" >GENDER</div>
<div class="text-wrapper-3" >AGE</div>
<div class="text-wrapper-4" >REGISTERED NUMBER</div>
<div class="text-wrapper-5" >DEPARTMENT</div>
<div class="text-wrapper-6" >MOBILE NUMBER</div>
<div class="text-wrapper-7" >EVENTS TO REGISTER</div>
<div class="text-wrapper-8" >EVENT REGISTRATION FORM</div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-9" >REGISTER</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}

style.css

.iphone-pro-max {
  background-color: #ffffff;
  overflow: hidden;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.iphone-pro-max .bg {
  position: absolute;
  top: 366px;
  left: 26px;
  width: 414px;
  height: 590px;
  aspect-ratio: 1;
  object-fit: cover;
}

.iphone-pro-max .REG {
  position: absolute;
  top: 0;
  left: 0;
  width: 440px;
  height: 507px;
  aspect-ratio: 2.51;
  object-fit: cover;
}

.iphone-pro-max .rectangle {
  position: absolute;
  top: 479px;
  left: 255px;
  width: 185px;
  height: 28px;
  background-color: #fffefe;
}

.iphone-pro-max .div {
  position: absolute;
  top: 113px;
  left: 31px;
  width: 371px;
  height: 74px;
  background-color: #631af5;
}

.iphone-pro-max .img {
  position: absolute;
  top: 217px;
  left: 33px;
  width: 369px;
  height: 76px;
}

.iphone-pro-max .rectangle-2 {
  position: absolute;
  top: 323px;
  left: 35px;
  width: 367px;
  height: 85px;
  background-color: #0af5f9;
}

.iphone-pro-max .rectangle-3 {
  position: absolute;
  top: 451px;
  left: 35px;
  width: 367px;
  height: 90px;
}

.iphone-pro-max .rectangle-4 {
  position: absolute;
  top: 560px;
  left: 35px;
  width: 367px;
  height: 81px;
}

.iphone-pro-max .rectangle-5 {
  position: absolute;
  top: 690px;
  left: 35px;
  width: 367px;
  height: 84px;
  background-color: #972b81;
}

.iphone-pro-max .rectangle-6 {
  position: absolute;
  top: 820px;
  left: 35px;
  width: 367px;
  height: 87px;
  background-color: #b01616;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 122px;
  left: 49px;
  width: 273px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 229px;
  left: 54px;
  width: 231px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-3 {
  position: absolute;
  top: 335px;
  left: 45px;
  width: 199px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-4 {
  position: absolute;
  top: 482px;
  left: 45px;
  width: 357px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-5 {
  position: absolute;
  top: 578px;
  left: 54px;
  width: 303px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-6 {
  position: absolute;
  top: 716px;
  left: 45px;
  width: 294px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-7 {
  position: absolute;
  top: 837px;
  left: 49px;
  width: 378px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-8 {
  position: absolute;
  top: 54px;
  left: 45px;
  width: 395px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-7 {
  position: absolute;
  top: 912px;
  left: 240px;
  width: 187px;
  height: 31px;
  background-color: #6eda15;
}

.iphone-pro-max .text-wrapper-9 {
  position: absolute;
  top: 912px;
  left: 263px;
  width: 189px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}
```


## OUTPUT:

<img width="1917" height="1077" alt="Screenshot 2026-12-07 184906" src="https://github.com/user-attachments/assets/74117ecd-41fb-4ac0-ab85-271febbc30b2" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
