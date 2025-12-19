- 基本要点，class是一个可以用逻辑表达式来定义的很多对象构成的整体，但是未必满足集合论公理体系。例如它可能有罗素悖论。
- [论坛回答](https://math.stackexchange.com/questions/3633690/the-concept-of-class-category-theory)
	- Take the category of groups. Its objects are groups, its arrows morphisms between groups. Ok, so how big is this category? Well, how many groups are there? ~~Set-many~~. As many as there are sets. So, on standard assumptions, *too many to form a set*.    
	  :LOGBOOK:
	  CLOCK: [2025-11-26 Wed 11:37:12]--[2025-11-26 Wed 11:37:13] =>  00:00:01
	  :END:
	  So we can't say that the category of groups comprises a *set* of objects (along with a set of the morphisms but let's not worry about them right now).
	  OK what *shall* we say? First option: just say that the category of groups comprises *groups*, plural (and the morphisms).
	  Second option: say that the category of groups comprises a (proper) class of groups (along with the collection of morphisms) -- where a proper class is a collection too big to be a set.
	  If you take the second option then further down the road we can wonder about how to handle this notion of classes-which-aren't-sets. But that's really for later. At least at the outset, it is fine to go the first way. In other words just talk of the data of a non-empty category as being the objects (plural, or at least one) and morphisms (plural, or at least one), and forget class talk. Steve Awodey's terrific *Category Theory* book, for one, goes this way.