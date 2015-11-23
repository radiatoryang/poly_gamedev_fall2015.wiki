### first, google "The Witness Jonathan Blow", and watch a video / or read a preview of this game

### next, read Working on the Witness pt. 7 by Casey Muratori http://mollyrocket.com/casey/stream_0015.html

- Why does Muratori call it "The Nebraska Problem"?
- What do you think Muratori's AAA job title would be? (see week 1 reading, "The Door Problem")
- In the end, what implementation does Muratori use, and why?
- In your opinion, did Muratori spend too much time on this problem, or the right amount of time? Why?

***
add responses below here
***

Muratori calls it the “The Nebraska Problem” because he noticed a resemblance between the cornfields of Nebraska to his own problem. “Due to its resemblance of this cornfield property, I took to calling the problem with blue noise “The Nebraska Problem.” I think Muratori would be a level designer. He spends a significant amount of time on this problem and that is something based in the level. Too much grass vs too little grass and all that. Muratori also looks into more problems with the grass disbursement and that is something I feel a level designer is more concerned with. Muratori used a staggered concentric intersection implementation in order to create the grass without randomness. I think Muratori spent too much time on this problem. It falls into a place where a perfectioness might freak out but a normal person would never even notice it.

-Luciano Del Valle
***
Casey Muratori calls it “The Nebraska Problem” because he noticed the similarity between his problem and the cornfields in Nebraska while sitting in the back of a car, driving through a highway. He noticed the cornfields, when seen from certain angles, “suddenly look very regular and you can see the long, narrow gap between rows.” Muratori’s AAA job title would be a tools programmer. In the end, Muratori used a staggered concentric intersection implementation. He decided that this was the best implementation as it provided the best result and that logically it makes sense. It makes sense that in most of his previous implementations require a random factor, which will inevitably create the rows of gaps, but rather using a method without randomness (and not caring so much as to the pattern), was the best solution as “randomness is never optimal.” In my opinion, Muratori spent the right amount of time on this problem. The insight that he gathers from the discoveries that he find may be of use in the future and thus is valuable enough to justify the amount of time spent on this digression. - Kevin Kong


***


Muratori calls it the Nebraska problem because the pattern of the grass's distribution resembled a Nebraskan "cornfield".(Muratori)
I think Muratori's AAA job title would be level designer, due to him being concerned with the layout of grass in a level.
In the end, Muratori uses a "Staggered Concentric Intersection Packing", specifically because it is a non-random approach, were he could get the optimal solution every time he ran it, and because it used two sets of curves, so that no spot would ever have a unobstructed straight line through the grass.(Muratori)
I think Muratori spent the right amount of time on this problem, as he kept trying until he found a working solution to his problem. It was a problem that had to be solved, justifying the amount of time he spent working on it. 

-Brian Kravets



***

Muratori calls it "The Nebraska Problem" because he compares his current problem with looking out the window of a car into cornfields in the state of Nebraska. "Due to its resemblance of this cornfield property, I took to calling the problem with blue noise 'The Nebraska Problem'."

I believe Muratori's AAA job title would be a Core Engine Programmer.

Muratori used a Staggered Concentric Intersection Packing implementation because after trying out many algorithms that used a factor of randomness, he decided to go with this in which "there's no real randomness" and that it used two curvatures. This left no gaps to be shown except when in front view. Thus he successfully fixed the Nebraska Problem he had.

I believe Muratori spent the right amount of time trying to fix his problem because nothing is ever wasted when trying different ways to fix a programming problem. The algorithms that he used all showed different results which in turn may help to reference in the future. It was also the fact that it was a problem he had to solve.
--Jonghun(Peter) Pak

***

It's called the Nebraska problem because the way the grass looked from his point of view was similar to the patterns seen in nebraska's cornfields. I believe Muratori's AAA job would be a level designer simply because he was concerned about the way a field looked which is similar to how level designers are concerned with the layout of the level and how it looks compared to other games. 

In the end, Muratori uses a "Staggered Concentric Intersection Packing" because it allowed him to get the best solution everytime he implemented that method. Also it uses curves and left no gaps, which essentially solved the nebraska problem.(Muratori)

I think Muratori spent the right amount of time on this problem. He kept pushing until he found a solution and it didn't take an obscenely large amount of time to do it too.
- Granville Jones

***

Muratori calls it “The Nebraska Problem” because as he was driving down a highway in Nebraska he noticed that at first the corn in a field looks randomly distributed but once you reach a certain angle the stalks fall into a pattern. This was similar to a visual issue he was encountering while using blue noise. I think Muratori would probably be an environment artist, or more accurately, an environment engineer because of the precise way he approaches each nuance that comes with designing an environment. In the end he ended up using two axis of curvature, placing points of the pattern where concentric rings of the circles intersect. Instead of evenly spaced concentric rings he staggered every third ring and offset the radius a bit. To be completely honest I think he spent a bit too long on this problem. The initial field made using blue noise didn’t actually look that bad, and “The Nebraska Effect” was extremely subtly, with small gaps that weren’t even straight. His end product looks nice but not vastly different from what he started out with. 

~Alexis Zerafa

***
Muratior calls it "The Nebraska Problem" because he compared a Nebraskan cornfield to that of a problem with the distribution of grass. 
Muratori's AAA title would be a level designer because he is concerned about how then level is designed, even though he is just talking about the distribution of grass on the ground.
Muratori ended up using the staggered concentric intersection pattern because it allowed him to have grass where it would cover the area without having any noticeable gaps except where you stand.
I thought that he spent the right amount of time on this problem because the design of the level depends on many things. The grass may seem insignificant for some people but for others, those small details can affect how a game is seen/ played.

-Timothy Seid

***

"The Nebraska Problem" was named due to the fact that the author passed a cornfield in Nebraska and noted that different angles offered different views and coverage of gaps in the corn rows.
Muratori's AAA title would be Core Engine Programmer.
He made a hexagonal structure and then took every third ring and staggered it. This eliminated the randomness from his previous attempts.
Honestly, I feel like he spent a bit too much time on something like this. As he showed us in the pictures, the changes are not drastically different. I do agree that his final product looks great compared what the original one is, but whether or not it would be severely noticed by the player or other people will depend.

--Kevin Peng

***

Casey Muratori defines "The Nebraska Problem" by describing the highways of Nebraska. He says that the cornfields in Nebraska all have essentially the same property of distribution. When you look at the cornfields from a right angle, you can see narrow gaps between the rows (Muratori). 

From his description in the article, it seems like he would be the Core Engine Programmer because he's working for optimization. 

In the end Muratori uses what he calls the "Staggered Concentric Intersection Packing" method. He took two circles and placed the points of his pattern where concentric rings of the aforementioned circles intersected. He then staggered every third concentric circle ring in order to hide the gaps. 

Personally, it seems like he may have spent too long on this problem. I think long-term, it was a good thing that he solved this issue, but in terms of releasing the game, he mentions that he went past his deadline. It's important to have optimized code, especially as he mentions that the game would use enough memory and power as it is for other pieces of the game. However, I don't think, as a player, that I would have been upset or affected by the fact that there were visible rows of empty space between the shrubs. 

Kat Park
***