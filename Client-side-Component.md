## Client side component
A client-side component is a modular and reusable piece of code that is designed to run in a web browser on the client-side (i.e., on the user's device). It typically consists of HTML, CSS, and JavaScript code that can be used to build interactive user interfaces and dynamic web applications.

## Choosing a preferable rank
This small menu is a small client-side component, i actually used twice in my application. 

### HMTL
``` HTML
          <article>
            <img class="editStandard" src="/images/icons/change.png">
            <fieldset class="sliderStandard">
              <label for="rankStandard" class="slideStandard" id="slideStandard-1">
                <p>champ</p>
                <input required type="radio" id="optie-1" name="rank" value="champ">
                <div id="img-optie-1"></div>
              </label>
              <label class="slideStandard" id="slideStandard-2">
                <p>champ 2</p>
                <input required type="radio" id="optie-2" name="rank" value="champ2">
                <div id="img-optie-2"></div>
              </label>
              <label class="slideStandard" id="slideStandard-3">
                <p>champ 3</p>
                <input required type="radio" id="optie-3" name="rank" value="champ3">
                <div id="img-optie-3"></div>
              </label>
            </fieldset>
            <div class="gamemodeStandardText">
              <h4>standard</h4>
              <h5>3v3</h5>
            </div>
          </article>
          <article>
            <img class="editDoubles" src="/images/icons/change.png">
            <fieldset class="sliderDoubles">
              <label for="rankDoubles" class="slideDoubles" id="slideDoubles-1">
                <p>champ</p>
                <input type="radio" id="optie-1" name="rank" value="champ">
                <div id="img-optie-1"></div>
              </label>
              <label class="slideDoubles" id="slideDoubles-2">
                <p>champ 2</p>
                <input type="radio" id="optie-2" name="rank" value="champ2">
                <div id="img-optie-2"></div>
              </label>
              <label class="slideDoubles" id="slideDoubles-3">
                <p>champ 3</p>
                <input type="radio" id="optie-3" name="rank" value="champ3">
                <div id="img-optie-3"></div>
              </label>
            </fieldset>
            <div class="gamemodeDoublesText">
              <h4>standard</h4>
              <h5>3v3</h5>
            </div>
          </article>
          <div>
            <img class='currentImgStandard' src="<%= data[0].rankStandard %>">
          </div>
          <div>
            <img class='currentImgDoubles' src="<%= data[0].rankDoubles %>">
          </div>
```

In this html there are two articles, each articles contains a gamemode preferable rank. The first one is standard, which means a 3vs3 and the other being doubles 2vs2. 

### JS
``` Javascript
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
  checkboxes.style.opacity = "0";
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

Here you can see different things happening, so lets begin from the start. In the articles each contains an edit button, one for standard and one for double. For example if i select the standard one, it opens the openMenu whit the parameter 'standard'. Next in the openmenu function where the parameter is passed on. With this openMenu function it will check if type 'standard' is the same as the passed on parameter in which this case is true, now the function knows to use the standard menu which is the one for standard. Simultaneously the openMenu pops the little menu open. In the menu there are three options to choose from, champ 1, champ 2 and champ3. If for exmple the user chooses champ 3 voor standard as there preference, the next function is being called, this function is chooseRank, which passes two other parameters. These first parameters is like before 'standard', the function now knows which gamemode it is. The second parameter is one item of the array of prefRanked Array, in our case this would be champ3 which is prefRanked[2]. After choosen the champ 3 rank the image src is being replaced by this item in the array. And will set of the next function called Closemenu which you can already guess closes the menu, leaving the user with there new prefenced rank img.

Next when the menu is open, in this menu you can find the ranks the user wants to find other gamers in.

## Loading screen 
The next component i made is a loading were i could integrate my Useless facts API. 

### HTML
``` HTML
<div id="loading-screen">
    <h2>saving...</h2>
    <p class="factholder">a random fact</p>
  </div>
```

In this EJS file I divided my content in to two part, the loading screen and the content. 

### JS
``` Javascript
const SaveBtn = document.querySelector('.saveButton');
const loadingContent = document.querySelector('#loading-screen');
const pageContent = document.querySelector('#content-screen');
const BodyEl = document.querySelector("body");
const factsHolder = document.querySelector(".factholder");
const apiUrl = "https://uselessfacts.jsph.pl/random.json?language=en";

SaveBtn.addEventListener('click', () => {
  loadingContent.style.display = "flex";
  pageContent.style.display = "none";

  // wacht 3 seconden voordat het loading scherm verdwijnt
  setTimeout(function () {
    fetch(apiUrl)
    .then(response => response.json())
    .then(fact => {
      factsHolder.innerHTML = fact.text;
      console.log(fact)
    })
    .catch(error => console.error(error));
    loadingContent.style.display = "none";
    pageContent.style.display = "flex";
    BodyEl.style.height = "100vh";
  }, 4000);
});
```
In my API research i already gave explanation on how this API works.

<img width="195" alt="image" src="https://user-images.githubusercontent.com/112825800/231841035-e9c9459b-8842-4725-b8aa-1dfb840b9368.png">
