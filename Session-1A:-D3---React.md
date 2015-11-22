# D3 + React
What is react? It's a way of grouping components, so that you can share components with other people working on a project.

## Notes
What do you use React for?

d3's enter, update exit pattern is great but hard to manage when dealing with many updates, with React you can have React manage the updates.

React is good for large code bases. 

Miles' ([@milroc](https://twitter.com/milr0c)) d3 + x framework comparison block: http://bl.ocks.org/milroc/d22bbf92231876505e5d

### How to make react work with d3

3 main approaches

1. react does all of the layout, use d3 to calculate the positions but react does the layout. 
drawbacks: you lose the transitions that d3 provides because react doesn't handle the transitions well

2. d3 calculates the data, and both d3 and react handle the rendering. d3 handles all of the attributes on the elements and therefore handles the transitions

3. shared control of DOM
	*not recommended
	react acts as container, d3 enters/updates/exits

Warning: need to careful because of react's virtual DOM: Some believe it is best to let react modify the DOM and own the DOM, but d3 also thinks it owns the DOM too so there is where the conflict can arise.  

-react controls elements, d3 controls attributes
	react doesn't care about attributes if don't tell them about it

-bit of conflict with who owns the DOM
-React coming out with animation updates*

## Resources
[Shirley Wu on On D3, React, and a little bit of Flux](https://medium.com/@sxywu/on-d3-react-and-a-little-bit-of-flux-88a226f328f3#.nyvvgt3l5)
## Outcomes