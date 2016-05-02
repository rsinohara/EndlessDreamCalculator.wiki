Here's what I see us doing.


1. Angular views
2. Skill cost calculation (for current level)
3. Total skill cost calculation (for each ability and each char)
4. Reverse cost calculator for skills and for char

Then, if we see value on that (I thought at first it would be really hard, but now I know it's feasible)
5. Self buffs calculation
6. Party buff AVERAGE calculation
7. Char final AVERAGE stats.

For 5-7, we'd need to take in prestige level and items, but they are 'well behaved' (no need to figure out formulas and stuff).
  

1.Angular views
  
I have extracted some skill costs formulas, they are now on a ASP.MVC backend. They need refactoring, so porting them to javascript would be no problem. I've been looking into Angular, since I never used it. I'm confident I can port the formulas and all, but I don't have the experience to create the underlying views. I'd probably spaghettize the whole thing more.

So as I figure out the values (and possibly new formulas) for the remaining classes, the rest could work on the views. When they are done I'll have a go at porting them and you can (probably) improve what I do. I'm versed in javascript but I doubt I'll do a decent job. But I'll get it to work.

I think the fist thing we can agree on is to define what the UI will do. I'm creating a separate file for that.
