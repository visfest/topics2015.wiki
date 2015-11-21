really fast: acceleration at the hardware level, which is webGL for now. 

Another example to look to what video games do: shadow dom/virtual dom & try to be smart to how to apply it. You can also do this with canvas - build on an offline canvas, and then put it up.  

When you just want to make it fast & hear about technology: use webgl.  Or, you can just use parts of D3 that don't need the DOM.  Layouts & computations & scales.  Then use webGL for the rendering.  (note - this seems to be a theme: to use D3 to set things up, and something else to render).  