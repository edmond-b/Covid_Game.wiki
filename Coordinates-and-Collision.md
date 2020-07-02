## Hero

![](https://i.ibb.co/KyScK6P/hero-coordinates.png)

Width: 64 pixels\
Height: 72 pixels

Top: position.y = 0\
Bottom: position.y + Height

Left: position.x = 0\
Right: position.x + Width

## Platform

![](https://i.ibb.co/SKZ6Lsk/platform-coordinates.png)

## Coordinates + Collision

The X and Y coordinates start at the top left of the canvas.

X increases when moved right, and decreases when moved left\
Y increases when moved down, and decreases when moved up

Hero and Platform have attributes matching their 4 sides: top, bottom, left, right

The platform has ‘boundaries’ (marked in red dashes) on each of its 4 sides, if the hero goes in-between them a method gets called depending on the side touched.

* If hero.right goes in between the 'boundary' of platform.left then hero.position.x cannot increase, vice versa with hero.left and platform.right.

* If hero.top touches platform.bottom it's jumping speed goes into a positive value so it will increase hero.position.y - i.e fall!

* If hero.bottom touches platform.top AND is in between platform.left and platform.right then position hero.bottom on platform.top and stop it from falling

![](https://github.com/edmond-b/Covid_Game/blob/master/resources/Untitled.png)

 