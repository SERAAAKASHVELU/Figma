# Ex08 Event Registration Web Application
## Date:08:12:2026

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
login.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="loginpage" ><img class="join-us-today" src="img/join-us-today-instagram-reel-design-com-1.png" />
<img class="sec-logo" src="img/sec-logo-01as-2048x412-1.png" />
<div class="text-wrapper" >Password:</div>
<div class="ellipse" ></div>
<div class="div" >Login</div>
<div class="rectangle" ></div>
<div class="text-wrapper-2" >UserName:</div>
<div class="rectangle-2" ></div>
<img class="arrow" src="img/arrow-1.svg" />
<img class="polygon" src="img/polygon-1.svg" />
<div class="text-wrapper-3" >login</div>
<div class="click-to" >click&nbsp;&nbsp;to</div></div>
</body>
</html>

login.css

.loginpage {
  background-color: #d9dcdc;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.loginpage .join-us-today {
  position: absolute;
  top: 0;
  left: 0;
  width: 700px;
  height: 840px;
  object-fit: cover;
}

.loginpage .sec-logo {
  position: absolute;
  top: 13px;
  left: 9px;
  width: 668px;
  height: 134px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.loginpage .text-wrapper {
  position: absolute;
  top: 535px;
  left: 103px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.loginpage .ellipse {
  position: absolute;
  top: 266px;
  left: 248px;
  width: 216px;
  height: 100px;
  background-color: #e12c2c;
  border-radius: 108px / 50px;
}

.loginpage .div {
  top: 292px;
  left: 304px;
  font-size: 40px;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.loginpage .rectangle {
  top: 435px;
  left: 296px;
  width: 207px;
  background-color: #8ecf96;
  position: absolute;
  height: 44px;
}

.loginpage .text-wrapper-2 {
  position: absolute;
  top: 435px;
  left: 103px;
  width: 182px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
}

.loginpage .rectangle-2 {
  top: 542px;
  left: 301px;
  width: 202px;
  background-color: #6ee38f;
  position: absolute;
  height: 44px;
}

.loginpage .arrow {
  position: absolute;
  top: 644px;
  left: 241px;
  width: 127px;
  height: 53px;
}

.loginpage .polygon {
  position: absolute;
  top: 676px;
  left: 379px;
  width: 247px;
  height: 50px;
}

.loginpage .text-wrapper-3 {
  top: 690px;
  left: 533px;
  font-size: 30px;
  position: absolute;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.loginpage .click-to {
  position: absolute;
  top: 690px;
  left: 402px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

```

## OUTPUT:
![alt text](loginpage.png)
![alt text](Eventpage.png)
![alt text](Registrationpage.png)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
