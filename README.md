# Ex08 Event Registration Web Application
## Date:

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

Page-1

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

style.css

.iphone-pro-max {
  background-color: #fb0075;
  width: 100%;
  min-width: 607px;
  min-height: 1187px;
  position: relative;
}

.iphone-pro-max .sec-logo {
  position: absolute;
  top: 0;
  left: 3px;
  width: 603px;
  height: 121px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.iphone-pro-max .rectangle {
  position: absolute;
  top: 197px;
  left: 70px;
  width: 521px;
  height: 673px;
  background-color: #d9d9d9;
}

.iphone-pro-max .div {
  position: absolute;
  top: 373px;
  left: 112px;
  width: 380px;
  height: 107px;
  background-color: #f1eeee;
}

.iphone-pro-max .rectangle-2 {
  position: absolute;
  top: 594px;
  left: 110px;
  width: 382px;
  height: 100px;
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
  top: 753px;
  left: 367px;
  width: 156px;
  height: 52px;
  background-color: #fdfdfd;
}

.iphone-pro-max .text-wrapper-3 {
  position: absolute;
  top: 759px;
  left: 375px;
  width: 135px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

Page-2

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
  width: 100%;
  min-width: 607px;
  min-height: 1187px;
  position: relative;
}

.iphone-pro-max .sport {
  position: absolute;
  top: 0;
  left: 0;
  width: 607px;
  height: 1187px;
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
  top: 150px;
  left: 145px;
  width: 372px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

Page-3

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
<img class="img" src="img/rectangle-2.svg" />
<div class="div" ></div>
<img class="rectangle-2" src="img/rectangle-4.svg" />
<img class="rectangle-3" src="img/rectangle-5.svg" />
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="text-wrapper" >FULL NAME</div>
<div class="text-wrapper-2" >GENDER</div>
<div class="text-wrapper-3" >AGE</div>
<div class="text-wrapper-4" >REGISTERED NUMBER</div>
<div class="text-wrapper-5" >DEPARTMENT</div>
<div class="text-wrapper-6" >MOBILE NUMBER</div>
<div class="text-wrapper-7" >EVENTS TO REGISTER</div>
<div class="text-wrapper-8" >REGISTER</div>
<div class="text-wrapper-9" >EVENT REGISTRATION FORM</div>
<div class="rectangle-7" ></div></div>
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
  width: 100%;
  min-width: 607px;
  min-height: 1187px;
  position: relative;
}

.iphone-pro-max .bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 607px;
  height: 1187px;
  aspect-ratio: 1;
  object-fit: cover;
}

.iphone-pro-max .REG {
  position: absolute;
  top: 0;
  left: 0;
  width: 607px;
  height: 445px;
  aspect-ratio: 2.51;
  object-fit: cover;
}

.iphone-pro-max .rectangle {
  position: absolute;
  top: 113px;
  left: 31px;
  width: 428px;
  height: 74px;
  background-color: #631af5;
}

.iphone-pro-max .img {
  position: absolute;
  top: 217px;
  left: 34px;
  width: 422px;
  height: 76px;
}

.iphone-pro-max .div {
  position: absolute;
  top: 323px;
  left: 35px;
  width: 420px;
  height: 85px;
  background-color: #0af5f9;
}

.iphone-pro-max .rectangle-2 {
  position: absolute;
  top: 451px;
  left: 35px;
  width: 420px;
  height: 90px;
}

.iphone-pro-max .rectangle-3 {
  position: absolute;
  top: 560px;
  left: 35px;
  width: 424px;
  height: 81px;
}

.iphone-pro-max .rectangle-4 {
  position: absolute;
  top: 802px;
  left: 35px;
  width: 422px;
  height: 84px;
  background-color: #972b81;
}

.iphone-pro-max .rectangle-5 {
  position: absolute;
  top: 923px;
  left: 35px;
  width: 420px;
  height: 87px;
  background-color: #b01616;
}

.iphone-pro-max .rectangle-6 {
  position: absolute;
  top: 1087px;
  left: 303px;
  width: 265px;
  height: 77px;
  background-color: #07f893;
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
  width: 417px;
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
  top: 821px;
  left: 63px;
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
  top: 940px;
  left: 63px;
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
  top: 1106px;
  left: 341px;
  width: 189px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-9 {
  position: absolute;
  top: 24px;
  left: 63px;
  width: 505px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-7 {
  position: absolute;
  top: 409px;
  left: 257px;
  width: 311px;
  height: 42px;
  background-color: #ffffff;
}

Page-4





## OUTPUT:


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
