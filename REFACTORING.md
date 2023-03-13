# Refactor
assignment:
Pick (minimum) 5 of the Clean Code JavaScript concepts from the GitHub repo and refactor parts of your client and or server-side JavaScript code.

## Functions
**Before**
``` javascript
function ChoosingRankStandard(Rank) {
    CurrentStandardImg.src = Rank;
    closeMenuStandard();
    console.log(CurrentStandardImg)
}
```
**After**
``` javascript
function PreferedRankForMatchingStandard(Rank) {
    CurrentStandardImg.src = Rank;
    closeMenuStandard();
}

```

## Variables
**Before**
``` javascript
function checkBoxLimit() {
    var checkBoxGroup = document.forms['teammateSettings']['check'];
    var limit = 2;
    for (var i = 0; i < checkBoxGroup.length; i++) {
        checkBoxGroup[i].onclick = function () {
            var checkedcount = 0;
            for (var i = 0; i < checkBoxGroup.length; i++) {
                checkedcount += (checkBoxGroup[i].checked) ? 1 : 0;
            }
            if (checkedcount > limit) {
                const warningText = document.querySelector('.settings section:nth-of-type(2) form > section > p');
                alert("You can select maximum of " + limit + " checkboxes.");
                warningText.style.color = "red";
                setTimeout(function() {
                    warningText.style.color = "white";
                }, 1000);
                this.checked = false;
            }
        }
    }
}
```
**After**
``` javascript
function checkBoxLimit() {
    var checkBoxGroup = document.forms['teammateSettings']['check'];
    var checkBoxlimit = 2;
    for (var i = 0; i < checkBoxGroup.length; i++) {
        checkBoxGroup[i].onclick = function = () => {
            var checkedcount = 0;
            for (var i = 0; i < checkBoxGroup.length; i++) {
                checkedcount += (checkBoxGroup[i].checked) ? 1 : 0;
            }
            if (checkedcount > checkBoxlimit ) {
                const warningText = document.querySelector('.settings section:nth-of-type(2) form > section > p');
                warningText.style.color = "red";
                setTimeout(function() {
                    warningText.style.color = "white";
                }, 1000);
                this.checked = false;
            }
        }
    }
}
```
## Formatting
**Before**
``` javascript
const EditRankStandard = document.querySelector('.editStandard');
const EditRankDoubles = document.querySelector('.editDoubles');

let CurrentStandardImg = document.querySelector('.currentImgStandard');
const StandardRank = document.querySelector('.gamemodeStandardText');

let CurrentDoublesImg = document.querySelector('.currentImgDoubles');
const DoublesRank = document.querySelector('.gamemodeDoublesText');

const rankMenuDoubles = document.querySelector('.sliderDoubles');
const champDoubles = document.querySelector('#slideDoubles-1');
const champ2Doubles = document.querySelector('#slideDoubles-2');
const champ3Doubles = document.querySelector('#slideDoubles-3');

const rankMenuStandard = document.querySelector('.sliderStandard');
const champStandard = document.querySelector('#slideStandard-1');
const champ2Standard = document.querySelector('#slideStandard-2');
const champ3Standard = document.querySelector('#slideStandard-3');
```
**After**
``` javascript
const editRankStandard = document.querySelector('.editStandard');
const editRankDoubles = document.querySelector('.editDoubles');

let currentStandardImg = document.querySelector('.currentImgStandard');
const standardRank = document.querySelector('.gamemodeStandardText');

let currentDoublesImg = document.querySelector('.currentImgDoubles');
const doublesRank = document.querySelector('.gamemodeDoublesText');

const rankMenuDoubles = document.querySelector('.sliderDoubles');
const champDoubles = document.querySelector('#slideDoubles-1');
const champ2Doubles = document.querySelector('#slideDoubles-2');
const champ3Doubles = document.querySelector('#slideDoubles-3');

const rankMenuStandard = document.querySelector('.sliderStandard');
const champStandard = document.querySelector('#slideStandard-1');
const champ2Standard = document.querySelector('#slideStandard-2');
const champ3Standard = document.querySelector('#slideStandard-3');

```
## Remove duplicates in code
**Before**
```
const prefRanked = ['/images/icons/champ.png', '/images/icons/champ2.png', '/images/icons/champ3.png'];

function preferedRankForMatchingStandard(Rank) {
    currentStandardImg.src = Rank;
    closeMenuStandard();
}

function choosingRankDoubles(Rank) {
    currentDoublesImg.src = Rank;
    closeMenuDoubles();
}

// addEventListener
champStandard.addEventListener('click', preferedRankForMatchingStandard.bind(this, prefRanked[0]));
champ2Standard.addEventListener('click', preferedRankForMatchingStandard.bind(this, prefRanked[1]));
champ3Standard.addEventListener('click', preferedRankForMatchingStandard.bind(this, prefRanked[2]));
EditRankStandard.addEventListener('click', openMenuStandard);

champDoubles.addEventListener('click', choosingRankDoubles.bind(this, prefRanked[0]));
champ2Doubles.addEventListener('click', choosingRankDoubles.bind(this, prefRanked[1]));
champ3Doubles.addEventListener('click', choosingRankDoubles.bind(this, prefRanked[2]));
editRankDoubles.addEventListener('click', openMenuDoubles);

function openMenuStandard() {
    currentStandardImg.style.display = "none";
    standardRank.style.display = "none";
    rankMenuStandard.style.display = "block";
}

function closeMenuStandard() {
    currentStandardImg.style.display = "flex";
    standardRank.style.display = "flex";
    rankMenuStandard.style.display = "none";
}

function openMenuDoubles() {
    currentDoublesImg.style.display = "none";
    doublesRank.style.display = "none";
    rankMenuDoubles.style.display = "block";
}

function closeMenuDoubles() {
    currentDoublesImg.style.display = "flex";
    doublesRank.style.display = "flex";
    rankMenuDoubles.style.display = "none";
}
```
**After**
``` javascript
const prefRanked = ['/images/icons/champ.png', '/images/icons/champ2.png', '/images/icons/champ3.png'];

function chooseRank(type, Rank) {
  const currentImg = type === 'standard' ? currentStandardImg : currentDoublesImg;
  const rankElement = type === 'standard' ? standardRank : doublesRank;
  const rankMenu = type === 'standard' ? rankMenuStandard : rankMenuDoubles;

  currentImg.src = Rank;
  closeMenu(type);
}

function openMenu(type) {
  const currentImg = type === 'standard' ? currentStandardImg : currentDoublesImg;
  const rankElement = type === 'standard' ? standardRank : doublesRank;
  const rankMenu = type === 'standard' ? rankMenuStandard : rankMenuDoubles;

  currentImg.style.display = "none";
  rankElement.style.display = "none";
  rankMenu.style.display = "block";
}

function closeMenu(type) {
  const currentImg = type === 'standard' ? currentStandardImg : currentDoublesImg;
  const rankElement = type === 'standard' ? standardRank : doublesRank;
  const rankMenu = type === 'standard' ? rankMenuStandard : rankMenuDoubles;

  currentImg.style.display = "flex";
  rankElement.style.display = "flex";
  rankMenu.style.display = "none";
}

// addEventListeners
champStandard.addEventListener('click', chooseRank.bind(this, 'standard', prefRanked[0]));
champ2Standard.addEventListener('click', chooseRank.bind(this, 'standard', prefRanked[1]));
champ3Standard.addEventListener('click', chooseRank.bind(this, 'standard', prefRanked[2]));
EditRankStandard.addEventListener('click', openMenu.bind(this, 'standard'));

champDoubles.addEventListener('click', chooseRank.bind(this, 'doubles', prefRanked[0]));
champ2Doubles.addEventListener('click', chooseRank.bind(this, 'doubles', prefRanked[1]));
champ3Doubles.addEventListener('click', chooseRank.bind(this, 'doubles', prefRanked[2]));
editRankDoubles.addEventListener('click', openMenu.bind(this, 'doubles'));

```

