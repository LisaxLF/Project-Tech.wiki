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