# Component for rendering the Game?

We need to have a `GameState` using which the entire game can be rendered at any time.

**Options for rendering of the Game:**

## Canvas
Canvas can directly be used but that will lead to imperative coding style. Using React components will force us to think declaratively and modularly. 

## React Canvas
[react-canvas](https://www.npmjs.com/package/react-canvas) looks like its not getting maintained since the last 2 years.

![image](https://user-images.githubusercontent.com/10586637/54229828-1d5c2880-452b-11e9-98cf-7e9837ec3c8d.png)

- Low number of weekly downloads (less than 1000) 👎
- High number of open issues 👎
- Last publish 2 years ago. 👎

Also, the main strength of react-canvas is to draw DOM-like objects (images, texts) on canvas element in very performant way. The Pacman game will need to render graphics (_like circles, squares_)
This is not a good option for the Pacman game.

## React-Konvo
[react-konva](https://www.npmjs.com/package/react-konva) is quite a populat choice:

![image](https://user-images.githubusercontent.com/10586637/54230121-c4d95b00-452b-11e9-84c7-aa15aef1840b.png)

- High number of weekly downloads(11,000) 👍
- High number of open issues 👍
- Last publish 2 days ago.👍

Also, 
>The purpose of react-konva is to reduce the complexity of the application and use well-known declarative way for drawing on canvas.

Thus, we'll be using the React-Konvo for the game.
