# Introduction
So you want to 07K Swap your Porsche 944 or 924S. There is already a lot of information on the internet about how this swap works at a high level, 
but I recently completed the swap and from start to finish, I felt like a compiled set of documents were missing. There is a Forum post on Rennlist that is over 140 pages long 
at the time of starting this repo, and I think some of the most critical information is buried so far down those pages that its almost impossible to find the pitfalls before you, well,
fall in to them.

So I am making this repository to document my full, start to finish swap. In the process, I hope that you, the reader, find everything you need to do the swap yourself.
To your benefit, hopefully, I'm going to make a few promises here at the beginning.

  - There will be absolutely no AI writing in this set of documents. AI has its uses, but it still writes slop for technical documentation
  - I will cite every torque spec I call out, so you can confirm for yourself before setting your torque wrench
  - I will link as many products as I can, especially for hard-to-find parts or things that are no longer available and what alternatives I used.
  - I will typically use FCP Euro as my source for parts unless they are not available through FCP Euro or the price is dramatically higher than other options. 
  - I completed this swap as an NA build with all the provisions to go mild-turbo in the future. There will not be a lot of detail about routing things like intercoolers until the day I get to that. For now (2026/2027), this will just cover the NA build. 

## Who Am I? 
Hey, my name is James. I have owned my 1988 924S, Cat, for 6 years. I am a systems engineer by trade and feel at this point, I am qualified to write up a technical how-to on this swap. I started it in January 2026 and it took me about a year to complete the swap, using mostly time on the weekend on the occasional afternoon. I'm sure some people could do it faster, but speed wasn't my goal. I set out on this journey to learn as much as I could. And I would encourage you to approach this problem the same way. Learn everything you can during the swap, and you'll not only finish with a really interesting car, but you'll benefit yourself. 

I've included a few pictures below of Cat before the swap. 

![Cat_the_porsche](images/cat_1.jpeg)

![Cat_the_porsche_in_snow](images/cat_2.jpeg)

## Assumptions

No good Technical Document is complete without a few documented assumptions, so here they are. 

 * I am assuming you are purchasing (or have purchased) the [Boost Brothers Garage 07K Swap](https://www.boostbrothersgarage.com/collections/944-07k-swap/products/944-07k-swap-full-kit) kit. They are the only ones on the market who make a kit, at the time of writing this document, and the entire kit is top notch. 

 * I am assuming you are purchasing an aftermarket ECU, and lightly assuming you are purchasing a Haltech Elite 750 (Discontinued Mid - 2026) or Haltech Nexus T2 (Elite 750 Successor). Any aftermarket ECU will do, but it needs to be able to handle a 5 cylinder engine which some cheaper ones like Megasquirt don't tend to do, at least not elegantly. 

 * I am assuming you have at least turned a wrench a few times in your life. This swap is not particularly *hard*, that is to say, it requires no deep technical expertise, but it takes time and some experience to not feel completely overwhelming. 

 * I am assuming you want to learn. I will be going in to a lot of detail, as much as I can, in every section. I think its all worth reading, but I will try to emphasize the highlights. 

## Navigation
I have set up this repo in sections. Some of those sections you can skip, depending on a few choices. I recommend thinking about these choices before you start the project to determine what makes the most sense for you.

  - Section 0: [Choices](/sections/Section_0_Choices.md)
  - Section 1: [Parts and Equipment](/sections/Section_1_Parts_and_Equipment.md)
  - Section 2: [07K Engine Teardown & Rebuild](/sections/Section_2_07K_Engine.md)
  - Section 3: [944 Prep](/sections/Section_3_944_Prep.md)
  - Section 4: [07K Installation](/sections/Section_4_Install.md)
  - Section 5: [Cooling System](/sections/Section_5_Cooling.md)
  - Section 6: [Fuel System](/sections/Section_6_Fueling.md)
  - Section 7: [Oil System](/sections/Section_7_Oiling.md)
  - Section 8: [Wiring](/sections/Section_8_Wiring.md)
  - Section 9: [Starting / Tuning](/sections/Section_9_Starting_Tuning.md)
  - Section 10: [Break In & Long Term](/sections/Section_10_Break_in_and_Long_Term.md)

Throughout these pages I will also reference a few appendices.

  - Appendix A.1 [Torque Specs](appendix/A_1_Torque_Specs.md)
  - Appendix A.3 [Rennlist Forum Exported](appendix/A_3_Rennlist_Export.md)
  - Appendix A.5 [Misc](appendix/A_5_Misc.md)

And each page will have a section at the bottom with references. 

## Key References

In general, I pull a lot of information from a few places. I will call these Key References and I would recommend readers check these out in the event that your specific question is not answered by this repo. 

  - [07K Wiki - Engine Repair](https://the07k.wiki/wiki/Engine_Repair_Guides) - This is a great site to find VW Official documentation on tearing down the 07K. This documentation is heavily referenced in Section 2.
  - [Boost Brothers Garage Youtube Series](https://www.youtube.com/watch?v=d1Ank5WHWWI&list=PLt4oMuhVHqoRyyKUoMgcsZrmBzQoYSN6y&pp=0gcJCZUDOCosWNin) - Boost Brothers Garage obviously made the kit, so they know what they are talking about. There are a few pieces of key information in these videos. I will try to call them out in this repo as well, but some of us are visual learners. 
  - [Rennlist 07K Swap Forum Post](https://rennlist.com/forums/944-turbo-and-turbo-s-forum/803341-vw-audi-07k-2-5l-20v-i5-swap-thread.html) - This is where it all started, in 2014. Unfortunately, searching this forum is brutal. For convienence, I took a snapshot on 12/27/2026 and exported it to HTML using a Python Script. That is uploaded to this repo and linked in Appendix A.3. 


  