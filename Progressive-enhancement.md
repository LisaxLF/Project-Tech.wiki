## What is progressive enhancement
I thinks progressive enhancement is like starting with just HTML and get a working web component. And gradually adding more features with for example CSS as next layer. The last layer is javascript which adds even more features. Each layer should still be working on its own.

It's a web development strategy where you start with a basic, functional HTML document that works without any styling or JavaScript. You then add additional layers of presentation and functionality on top of this basic HTML, with CSS and JavaScript being the most common layers.

The key concept is that each layer builds on top of the previous layer, but never replaces it. This ensures that your website remains functional even if certain features, like JavaScript, are not available or not working properly. By focusing on the core content and functionality first, you ensure that your website is accessible to a wider range of users, including those on older devices or with slower internet connections.

### How does this look?
1. For example take the website from coolblue, this is their page with html, css and javasript its all working fine and it does look pretty and easy to use.
<img width="796" alt="coolblue" src="https://user-images.githubusercontent.com/112825800/231725401-e69a830e-5096-48eb-b113-8b181fc01d0b.png">

2. If you take the javascript away, you can see its taking of away some features but it does still work. I can still purchase this item.

<img width="739" alt="image" src="https://user-images.githubusercontent.com/112825800/231726300-9faa0ccb-e9ce-46e2-ae39-53b89d2feb88.png">

3. If you take the CSS away, it looks like a mess overall but it still does what i needs to do.
<img width="660" alt="image" src="https://user-images.githubusercontent.com/112825800/231727188-91a6da8e-2b80-4f90-a090-d7bd0f1ab01e.png">


## Implementation my application
For my application i want to the implement PE on the forms in my user settings. For getting new matches i will need an page with user settings with forms, so that the user can change their prefrences.

### HTML, CSS and JS
<img width="700" alt="image" src="https://user-images.githubusercontent.com/112825800/231729353-8ae3222c-5375-471c-a534-68540dffc1c8.png">

Whenever the user selects more than two checkboxes, then the browsers sends a alert to only pick two. After the alert the text changes red for a few seconds to emphasize the text to only pick two qualities.
### HTML, CSS
<img width="250" alt="image" src="https://user-images.githubusercontent.com/112825800/231797148-edfc0d19-076c-4b47-abc2-3a1a6299a950.png">

Here without the javascript the settings still work, unfortunately we lost some of the look due to the javascript being gone. Altough there is no way to stop the user from picking more than 2 qualities, the first two qualities they've selected will be send to the database. Therefor there can be a new match.

### HTML
<img width="500" alt="image" src="https://user-images.githubusercontent.com/112825800/231798638-29add910-a647-4278-a007-3476fd9cad18.png">

Eventhough the styling is completely gone the user can still make out which from belongs to which one.







