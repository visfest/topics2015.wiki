What is everybody interested in round table: 

creating full conversation, tech documentation, user communicate, storytelling, user annotation, notes over time, annotations own dataset, learning viz, as a starting point for exploration

#####let's look at some examples: 
* NYT example
* [Many Eyes](http://www.bewitched.com/manyeyes.html)
* [Comment Space](http://vis.stanford.edu/papers/commentspace) from [Heer](https://twitter.com/jeffrey_heer)'s lab - explore data, take a snapshot & add a comment, many people do this
* [storytellingwithdata.com](http://www.storytellingwithdata.com/)
* [Victor Powell](https://twitter.com/vicapow)'s [PCA example](http://setosa.io/ev/principal-component-analysis/)

As visualization evolves over time so does what's normal and what's different from normal.  What are the highlights that are important, because they are different? 

[Tamara](https://twitter.com/tamaramunzner) (paraphrased): you don't want to get to the point where the users are doing search for you - annotation aids the search. Ex: if you're letting the user hunt & peck, you're asking them to search for insights vs surfacing them. 

As the author of the viz, you should tell your story. Annotation tools allow others to suggest their interpretation/their story. 

Example: in the kindle you can see the most popular highlighted sections in the book. This can change how you experience the book by seeing what others see as important. 

With D3 - bind an annotation to a visual element or data point.  Or bind to a state (but how do you define that).  Or - this is the grid, and annotation shows up here.

Great [talk](https://github.com/1wheel/talks) by [Adam Pierce](https://twitter.com/adamrpearce) at Bloomberg (not sure if recorded). Render visualization as SVG, go to illustrator, add annotation exactly where they want it, then put back in. 

Annotation as a challenge around getting the right collaboration between automation & humans. 

Showing you what others have done, could be interesting. In the pixel space... or the dataspace.  

You draw it - show others have same misconceptions as you (or different).

[Veritasium example](https://www.youtube.com/watch?v=eVtCO84MDj8) mentioned by [zan](https://twitter.com/zanstrong) [to do: post explanation] 

[PhD Thesis on Designing Effective Multimedia for Physics Education](http://www.physics.usyd.edu.au/super/theses/PhD(Muller).pdf)

[Veratasium YouTube Channel](https://www.youtube.com/user/1veritasium/videos)

Look to things like [Google Maps](https://www.google.com/maps), [Open Street View](http://openstreetview.org/), etc.  What do others do?  

Using people to derive information. Example: [reCAPTCHA](https://www.google.com/recaptcha/intro/index.html) & a library example from [Susie](https://twitter.com/datatoviz).  The annotations people write can become the real data.  

Example: Rap Genius. Many companies have tried to crowd source annotations - this is an interesting example. [Rap Genius](http://rap.genius.com/): it's an interpretation of an abstract layer. Some will be way off-base. There is a level of accuracy, even if it's not totally right/wrong. There is a gatekeeper. --> Is it necessary to have a hierarchy in the annotation community?  Ex: [StackOverflow](http://stackoverflow.com/) & Wikipedia. If you are crowd-sourcing, how are you aware of the voices that you don't get. Ex [Wikipedia](https://en.wikipedia.org/wiki/Main_Page). But, there are ways to get around (Wikipedia [in-person-a-thons](https://en.wikipedia.org/wiki/Wikipedia:How_to_run_an_edit-a-thon)). 

####What are the challenges you've run into in adding annotations
on annotation -> you have to roll it yourself & lots of challenges: should it be a div? hovering? responsiveness? disappears? covering part of your viz? 

on commenting: 
  * comment systems are hard -> you don't want to construct your own 
  * what if you could upload your block, and have comment support built in
  * people have left comments on gist, but I don't notice that they're there (talk to Ian!)
  * in our space, critiquing is really hard -> everybody can agree with the extreme things (no 3-d bar charts) - but how do you ask for and give meaningful critique. Or, if somebody has questions about why, how do you have that conversation w/ the block. (what about multiple owners of a blockbuilder)
  * difficult if what you're commenting on is the interaction 
  * storage - taking responsibility - some services: [disqus](https://disqus.com/) & [firebase](https://www.firebase.com/)

how do you annotation things that are interactive - how do things in a viz tell you that they are interactive

Barrier to annotations are that they are hard & lots of work. Same problem [Susie](https://twitter.com/datatoviz) ran into with the legend.  Interested in building something like that for annotations. 

(1) Annotations as part of visualization (storytelling -> author created)
(2) Annotations as something outside of the viz (user created annotation), so you need storage, etc

Examples: [Palantir](https://www.palantir.com/) has annotation management -> annotation is a first class thing

Annotation doesn't have to be text.  Example: [Victor Powell](https://twitter.com/vicapow)'s [PCA](http://setosa.io/ev/principal-component-analysis/) where the circles would pulse to let you know you could interact with them. Another example: [Parable of Polygons](http://ncase.me/polygons/) - triangles/squares animate softly to let you know you can interact. 

Outcomes: components for D3 (teams to meet in the future), integration with blocks, list of good examples, writing down requirements. 

useful: [d3 jetpack](https://github.com/gka/d3-jetpack).

Split into two groups to talk about requirements for tools to help with user annotation or storytelling annotation. TODO: Links to notes.
