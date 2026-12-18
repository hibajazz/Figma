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
CODE  1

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
<div class="android-compact" ><img class="image" src="img/image-1.png" />
<div class="mocha-muse" >Mocha&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Muse</div></div>
</body>
</html>


global.html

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
/* @FONTWARNING[{"type": "restricted", "family": "Babylonica-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Babylonica-Regular";
  src: local("Babylonica-Regular");


style.css


.android-compact {
  background-color: #ffffff;
  overflow: hidden;
  width: 100%;
  min-width: 491px;
  min-height: 1250px;
  position: relative;
}

.android-compact .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 491px;
  height: 1250px;
  aspect-ratio: 0.67;
  object-fit: cover;
}

.android-compact .mocha-muse {
  position: absolute;
  top: 343px;
  left: 116px;
  width: 420px;
  font-family: "Babylonica-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}


CODE 2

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
<div class="image" ><img class="img" src="img/image-2.png" /></div>
</body>
</html>


global.css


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




style.css

.image {
  width: 695px;
  height: 1235px;
}

.image .img {
  position: fixed;
  top: 0;
  left: 174px;
  width: 442px;
  height: 1235px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

CODE 3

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
<div class="android-compact" ><img class="image" src="img/image-3.png" />
<div class="COFFEE-LOVERS" >COFFEE&nbsp;&nbsp;LOVERS</div>
<div class="GOLD-MEMBER" ><br/>GOLD&nbsp;&nbsp;MEMBER</div>
<div class="text-wrapper" >------------------</div>
<div class="div" >------------------</div>
<p class="element-off" ><span class="span" >&nbsp;</span>
<span class="text-wrapper-2" >10% off</span></p>
<div class="text-wrapper-3" >20% off</div>
<div class="buy-get" ><br/>Buy 1 Get 1</div>
<div class="on-selected" ><br/>on selected beverages</div>
<p class="p" >on your next coffee purchase</p>
<p class="on-desserts-and" >on desserts and bakery <br/>items</p>
<div class="code" >code&nbsp;&nbsp;:</div>
<div class="text-wrapper-4" >mocha10</div>
<div class="text-wrapper-5" >sweet20</div>
<div class="code-2" >code&nbsp;&nbsp;:</div>
<div class="text-wrapper-6" >-------------------------</div>
<div class="code-3" ><br/>code&nbsp;&nbsp;:</div>
<div class="SWEET-TREAT" >SWEET&nbsp;&nbsp;TREAT</div>
<div class="goldvip" ><br/>goldvip</div></div>
</body>
</html>



global.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Barrio-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Barrio-Regular";
  src: local("Barrio-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Barriecito-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Barriecito-Regular";
  src: local("Barriecito-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Baskervville-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Baskervville-Regular";
  src: local("Baskervville-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Bayon-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Bayon-Regular";
  src: local("Bayon-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Battambang-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Battambang-Regular";
  src: local("Battambang-Regular");
}


style.css

.android-compact {
  background-color: #ffffff;
  overflow: hidden;
  width: 100%;
  min-width: 412px;
  min-height: 1235px;
  position: relative;
}

.android-compact .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 1235px;
  aspect-ratio: 0.67;
  object-fit: cover;
}

.android-compact .COFFEE-LOVERS {
  position: absolute;
  top: 151px;
  left: 19px;
  font-family: "Barrio-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .GOLD-MEMBER {
  position: absolute;
  top: 726px;
  left: 18px;
  font-family: "Barriecito-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper {
  top: 397px;
  left: -13px;
  font-family: "Barriecito-Regular", Helvetica;
  position: absolute;
  font-weight: 400;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  top: 1008px;
  left: 8px;
  font-family: "Barriecito-Regular", Helvetica;
  position: absolute;
  font-weight: 400;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .element-off {
  position: absolute;
  top: 205px;
  left: 19px;
  font-family: "Baskervville-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .span {
  font-family: "Baskervville-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
}

.android-compact .text-wrapper-2 {
  font-size: 64px;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 513px;
  left: 19px;
  font-family: "Baskervville-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .buy-get {
  position: absolute;
  top: 782px;
  left: 19px;
  width: 303px;
  font-family: "Baskervville-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .on-selected {
  position: absolute;
  top: 864px;
  left: 21px;
  font-family: "Baskervville-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .p {
  position: absolute;
  top: 288px;
  left: 7px;
  font-family: "Baskervville-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .on-desserts-and {
  position: absolute;
  top: 587px;
  left: 19px;
  font-family: "Baskervville-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .code {
  position: absolute;
  top: 337px;
  left: 21px;
  font-family: "Bayon-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 337px;
  left: 160px;
  font-family: "Bayon-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 677px;
  left: 141px;
  font-family: "Bayon-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .code-2 {
  top: 677px;
  left: 20px;
  position: absolute;
  font-family: "Bayon-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-6 {
  top: 727px;
  left: 0;
  font-family: "Battambang-Regular", Helvetica;
  position: absolute;
  font-weight: 400;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .code-3 {
  top: 887px;
  left: 21px;
  position: absolute;
  font-family: "Bayon-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .SWEET-TREAT {
  position: absolute;
  top: 479px;
  left: 21px;
  font-family: "Barrio-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .goldvip {
  position: absolute;
  top: 887px;
  left: 145px;
  font-family: "Bayon-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

CODE 4

 index.html


<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="image" src="img/image-4.png" />
<div class="thank-you-for" >thank&nbsp;&nbsp;you&nbsp;&nbsp;for<br/>&nbsp;&nbsp;&nbsp;&nbsp;choosing&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; mochamuse........</div>
<div class="icon-button" ><img class="star" src="img/star.png" /></div></div>
</body>
</html>


global.css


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
/* @FONTWARNING[{"type": "restricted", "family": "Bahiana-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Bahiana-Regular";
  src: local("Bahiana-Regular");
}


style.css

.android-compact {
  background-color: #ffffff;
  overflow: hidden;
  width: 100%;
  min-width: 485px;
  min-height: 1235px;
  position: relative;
}

.android-compact .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 485px;
  height: 1235px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

.android-compact .thank-you-for {
  position: absolute;
  top: 421px;
  left: 32px;
  width: 449px;
  font-family: "Bahiana-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .icon-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--size-space-200);
  padding: var(--size-space-300);
  position: absolute;
  top: 28px;
  left: -44px;
  background-color: var(--color-background-brand-default);
  border-radius: var(--typography-primitives-scale-06);
  overflow: hidden;
  border: 1px solid;
  border-color: var(--color-border-brand-default);
}

.android-compact .star {
  position: relative;
  width: 20px;
  height: 20px;
}


styleguide.css

:root {
  --size-space-200: 8px;
  --size-space-300: 12px;
  --typography-primitives-scale-06: 32px;
  --color-background-brand-default: var(--color-primitives-brand-800);
  --color-border-brand-default: var(--color-primitives-brand-800);
  --color-primitives-brand-800: rgba(44, 44, 44, 1);
  --color-primitives-brand-100: rgba(245, 245, 245, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-color-mode="SDS-light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-mode="SDS-light"] {
  --color-background-brand-default: var(--color-primitives-brand-800);
  --color-border-brand-default: var(--color-primitives-brand-800);
}

[data-color-mode="SDS-dark"] {
  --color-background-brand-default: var(--color-primitives-brand-100);
  --color-border-brand-default: var(--color-primitives-brand-100);
}
```
## OUTPUT:
<img width="1038" height="692" alt="Screenshot 2026-12-11 194634" src="https://github.com/user-attachments/assets/c08621b2-7711-4391-9ed6-aabdbfce4168" />



## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
