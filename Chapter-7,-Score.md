Hello,

With sounds it feels a lot more like a game :)

Anyway - the player is getting no reward for his deeds so we want you to introduce score.
Player should be rewarded with +1 score for crushing an asteroid - and the score should be displayed in upper-right corner in form of `score: 32`

:email: 
> Each player should have separate score - however focus on one player first. Get into `Player.js` and add some variable to hold the score. The score display should get implemented in `Hud.js` - below I list you some methods convenient for displaying text:

```javascript
app.layer
  .fillStyle("#fff")
  .font("32px Arial")
  .textAlign("left")
  .fillText(text, x, y);
```

> If you will be looking for some help online - anything you can find regarding HTML5 Canvas applies to the `layer` - there is just a slight difference in setting properties - [you can read about it here](http://canvasquery.com/basics)

\-\-

Joshua Hal

Producer