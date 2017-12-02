Welcome to the **JsAnimScroll** wiki!

This **JavaScript library** was written for my own needs and for all those who were faced with the same choice:

_Is it necessary to use jQuery for page scroll animation?_

If you think you need to use jQuery to take advantage of the **smooth scrolling** of your web page then you are wrong, and this library is perfect for you.

Initially, the script contained only a linear animation method. Then I added [andjosh's](https://gist.github.com/andjosh/6764939) **easeInOutQuad** animation.

After reading a few articles about bezier curves, I wrote methods that allow smooth animations of scrolling based on the cubic bezier curve.

Finally, I used these methods to implement all the other smoothing time functions of the object's scroll animation.

**The library currently supports the following time functions:**
* **linear**
* **easeInOutQuad**
* **easeInOutBack**
* **custom cubic bezier function**

Over time, I will update the script with further predefined time functions.