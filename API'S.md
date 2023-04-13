## API
An API, or Application Programming Interface, is a set of protocols, routines, and tools for building software applications. It allows different software systems to communicate with each other and share data, functionality, and services.

## PUBLIC API
I really wanted to incorporate a Rocket League tracker API into my project, which would enable me to find real players and display their ranks and stats. This would allow me to populate the user profile cards with authentic data. However, I discovered that I can only use five endpoints for free a day, and would need to subscribe to the service for additional access. So i had to discover a new API who would still fit the theme. Eventually i found one that is not game related but does show fun facts whenever you save the preferences. 

### What API?
The api that I used in my project is called the random Useless facts API, like the name tells you it gives random fun facts. I incorporated this API whenever the user update their preferences in the settings. Everytime the user updates their preferences they will get a new random fun facts. 

### How does this API work?
To get an API working we will need an API URL. An API URL is a specific endpoint or address that allows developers to access and interact with an API. Next we need to use the fetch to interact with an API because it provides a simple and flexible way of making HTTP requests to the API's endpoints, allowing us to retrieve data, perform operations, and update the UI without blocking the user's interaction with the web page. The fetch API is a modern web API that provides a simple and flexible way of making HTTP requests to a server or API endpoint. The fetch API retrieves the data and puts it in the inter HTML of the "factsHolder", this is the p-tag in my EJS file. So with this code it shows the random fact for a brief moment of time before it returns to normal.

``` Javascript
// API
const apiUrl = "https://uselessfacts.jsph.pl/random.json?language=en";
const factsHolder = document.querySelector(".fact");

function getFact() {
  fetch(apiUrl)
    .then(response => response.json(
    ))

    .then(fact => {
      factsHolder.innerHTML = fact.text;
      console.log(fact)
    })
    .catch(error => console.error(error));
}

// LOADING SCREEN
const SaveBtn = document.querySelector('.saveButton');
const loadingContent = document.querySelector('#loading-screen');
const pageContent = document.querySelector('#content-screen');
const BodyEl = document.querySelector("body");

SaveBtn.addEventListener('click', (event) => {
  event.preventDefault();

  loadingContent.style.display = "flex";
  pageContent.style.display = "none";

  // wacht 3 seconden voordat het loading scherm verdwijnt
  setTimeout(function () {
    loadingContent.style.display = "none";
    pageContent.style.display = "flex";
    BodyEl.style.height = "100vh";
    getFact();
  }, 4000);
});

```
## WEB API
i also wanted to incorporate a web api from mozilla docs. The API i found most usefull was the vibration API. My matching application is made for mobile users especially, so whenever a user gets a new match or likes an other gamer, the phone can vibrate so the user gets another type of warning/notification.

### What API?
Most modern mobile devices include vibration hardware, which lets software code provide physical feedback to the user by causing the device to shake. The Vibration API offers Web apps the ability to access this hardware, if it exists, and does nothing if the device doesn't support it. [https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API]

### How does this API work?
This API is pretty simple to get working, i use the api whenever the user likes another gamer cause i didnt get the new matches working. If had more time i would use this API also whenever users gets a match. When the user likes another gamer they will get a short vibration as confirmation.

``` Javascript
const liked = document.querySelector(".swiperight")

liked.addEventListener("click", function (event) {
	// checks the Vibration API is supported
	if ("vibrate" in navigator) {
		// Vibrates 200ms stops for 100ms and another 200ms
		navigator.vibrate([200, 100, 200]);
	} else {
		// if the Vibration API is not supported
		console.log("Vibration not supported");
	}
});

```

## FETCH API
The Fetch API is a web API for making network requests using JavaScript. It provides a simple and powerful way to fetch resources (such as data or files) from a server or API endpoint and handle the response. I used this API for the fetch Fact API.


