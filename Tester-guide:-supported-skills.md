# Supported skills

For the most up-to-date list of skills supported, see the function skill_name_abbreviation_mapping():
[Current version of BMSkill.php](https://github.com/buttonmen-dev/buttonmen/blob/master/src/engine/BMSkill.php)

Currently, we support these skills (see below for explanations, ordered alphabetically by skill name):

* b : Boom
* B : Berserk
* c : Chance
* D : Doppelganger
* d : Stealth
* F : Fire
* f : Focus
* g : Stinger
* G : Rage
* h : Weak
* H : Mighty
* k : Konstant
* M : Maximum
* m : Morphing
* n : Null
* o : Ornery
* p : Poison
* q : Queer
* r : Reserve
* s : Shadow
* t : Trip
* v : Value
* w : Slow
* z : Speed
* \+ : Auxiliary
* & : Mad Swing
* ? : Mood Swing
* / : Option
* % : Radioactive
* \# : Rush
* ! : Turbo
* ` : Warrior
* ^ : Time and Space


Coming soon:
* J : Jolt


As a hint, if you start up a game and your view of the game is showing die recipes that don't agree with the button, then you're probably dealing with unsupported skills. 


Skill explanations:

* \+ : Auxiliary - These are optional extra dice. Before each game, both players decide whether or not to play with their Auxiliary Dice. Only if both players choose to have them will they be in play.

* B : Berserk - These dice cannot participate in Skill Attacks; instead they can make a Berserk Attack. These work exactly like Speed Attacks - one Berserk Die can capture any number of dice which add up exactly to its value. Once a Berserk Die performs a Berserk Attack, it is replaced with a non-berserk die with half the number of sides it previously had, rounding up.
    - Dice with both Berserk and Mighty skills will first halve in size, and then grow.
    - Dice with both Berserk and Speed skills may choose to make either kind of attack.
    - Dice with both Berserk and Weak skills will first halve in size, and then shrink.
    - Dice with both Radioactive and Berserk skills making a berserk attack targeting a SINGLE die are first replaced with non-berserk dice with half their previous number of sides, rounding up, and then decay

* b : Boom - Boom Dice are like normal dice with an additional attack, the Boom attack. To make a Boom Attack, remove one of your Boom Dice from play (neither player will score it). Choose one of your opponent's dice, and reroll it. Note that the targeted die is never captured, just re-rolled.

* c : Chance - If you do not have the initiative at the start of a round you may re-roll one of your Chance Dice. If this results in you gaining the initiative, your opponent may re-roll one of their Chance Dice. This can continue with each player re-rolling Chance Dice, even re-rolling the same die, until one person fails to gain the initiative or lets their opponent go first. Re-rolling Chance Dice is not only a way to gain the initiative; it can also be useful in protecting your larger dice, or otherwise improving your starting roll. Unlike Focus Dice, Chance Dice can be immediately re-used in an attack even if you do gain the initiative with them.  
    - Dice with both Chance and Focus skills may choose either skill to gain initiative.  
    - Dice with both Chance and Konstant skills always retain their current value.

* D : Doppelganger - When a Doppelganger Die performs a Power Attack on another die, the Doppelganger Die becomes an exact copy of the die it captured. The newly copied die is then rerolled, and has all the abilities of the captured die. For instance, if a Doppelganger Die copies a Turbo Swing Die, then it may change its size as per the rules of Turbo Swing Dice. Usually a Doppelganger Die will lose its Doppelganger ability when it copies another die, unless that die is itself a Doppelganger Die.
    - Dice with both Radioactive and Doppelganger first decay, then each of the "decay products" are replaced by exact copies of the die they captured
    - A Doppelganger die that captures a Rage die with a Power attack will retain Rage after it transforms

* F : Fire - Fire Dice cannot make Power Attacks. Instead, they can assist other Dice in making Skill and Power Attacks. Before making a Skill or Power Attack, you may increase the value showing on any of the attacking dice, and decrease the values showing on one or more of your Fire Dice by the same amount. For example, if you wish to increase the value of an attacking die by 5 points, you can take 5 points away from one or more of your Fire Dice. Turn the Fire Dice to show the adjusted values, and then make the attack as normal. Dice can never be increased or decreased outside their normal range, i.e., a 10-sided die can never show a number lower than 1 or higher than 10. Also, Fire Dice cannot assist other dice in making attacks other than normal Skill and Power Attacks.
    - Dice with both Fire and Mighty skills do not grow when firing, only when actually rolling.
    - Dice with both Fire and Weak skills do not shrink when firing, only when actually rolling.

* f : Focus - If you do not have the initiative at the start of a round you may reduce the values showing on one or more of your Focus Dice. You may only do this if it results in your gaining the initiative. If your opponent has Focus Dice, they may now do the same, and each player may respond by turning down one or more Focus Dice until no further moves are legal, or until one player allows the other to take the first turn. IMPORTANT: If you go first, any Focus Dice you have reduced may not be used as part of your first attack. (The second player has no such restriction.)  
    - Dice with both Chance and Focus skills may choose either skill to gain initiative.  

* J : Jolt - If a Jolt Die participates in an attack, then the player will take another turn and the Jolt die loses the Jolt skill. If a Jolt die is captured, then the player who captured it takes another turn.
    - If a die with both the Jolt and TimeAndSpace skills rerolls to an odd number, it still only gives one extra turn.

* k : Konstant - These dice do not reroll after an attack; they keep their current value. Konstant Dice can not Power Attack, and cannot perform a Skill Attack by themselves, but they can add OR subtract their value in a multi-dice Skill Attack.  
    - Dice with both Chance and Konstant skills always retain their current value.

* & : Mad Swing - These are a subcategory of Swing dice, whose size changes randomly when rerolled. At the very start of the game (and again after any round they lose, just as with normal Swing dice) the player sets the initial size of Mad Swing dice, but from then on whenever they are rolled their size is set randomly to any even-numbered legal size for that Swing type. The initial size of a Mad Swing die may be set to an odd number.

* M : Maximum - Maximum dice always roll their maximum value.

* H : Mighty - When a Mighty Die rerolls for any reason, it first grows from its current size to the next larger size in the list of "standard" die sizes (1, 2, 4, 6, 8, 10, 12, 16, 20, 30). 
    - Dice with both Fire and Mighty skills do not grow when firing, only when actually rolling.
    - Dice with both Berserk and Mighty skills will first halve in size, and then grow.

* ? : Mood Swing - These are a subcategory of Swing dice, whose size changes randomly when rerolled. At the very start of the game (and again after any round they lose, just as with normal Swing dice) the player sets the initial size of Mood Swing dice, but from then on whenever they are rolled their size is set randomly to that of a "real-world" die (i.e. 1, 2, 4, 6, 8, 10, 12, 20, or 30 sides) within the range allowable for that Swing type.

* m : Morphing - When a Morphing Die is used in any attack against a single target die, it changes size, becoming the same size as the die that was captured. It is then re-rolled. Morphing Dice change size every time they capture another die. If a Morphing die is captured, its scoring value is based on its size at the time of capture; likewise, if it is not captured during a round, its scoring value is based on its size at the end of the round.
    - Dice with both Radioactive and Morphing skills first morph into the size of the captured die, and then decay

* n : Null - When a Null Die participates in any attack, the dice that are captured are worth zero points. Null Dice themselves are worth zero points.  
    - Dice with both Null and Poison skills are Null.  
    - Dice with both Null and Value skills are Null.

* / : Option - Option dice are a stricter form of Swing dice, with only two values to choose from. This choosing happens at the same times that a Swing die's value would be chosen. Option dice's allowable sizes are indicated by putting two numbers on either side of the slash. For example, a button whose dice are 4, 8, 12, 12, 6/20 may choose that last die's size to be either 6 or 20, but no other value. 

* o : Ornery - Ornery dice reroll every time the player makes any attack - whether the Ornery dice participated in it or not. The only time they don't reroll is if the player passes, making no attack whatsoever. 
    - Dice that are both Ornery and Mood Swing (or Mad Swing) have their sizes randomized during ornery rerolls.

* p : Poison - These dice are worth negative points. If you keep a Poison Die of your own at the end of a round, subtract its full value from your score. If you capture a Poison Die from someone else, subtract half its value from your score.  
    - Dice with both Null and Poison skills are Null.  
    - Dice with both Poison and Value skills are Poison dice that score based on the negative of their current value rather than on their number of sides.

* q : Queer - These dice behave like normal dice when they show an even number, and like Shadow Dice when they show an odd number.  
    - Dice with both Queer and Trip skills always determine their success or failure at Trip Attacking via a Power Attack.

* % : Radioactive - If a radioactive die is either the attacking die or the target die in an attack with a single attacking die and a single target die, the attacking die splits, or "decays", into two as-close-to-equal-sized-as-possible dice that add up to its original size. All dice that decay lose the following skills: Radioactive (%), Turbo Swing(!), Mood Swing(?), Time and Space(^), [and, not yet implemented: Jolt(J)]. For example, a sX! (Shadow Turbo X Swing) with 15 sides that shadow attacked a radioactive die would decay into a s7 and a s8 sided die losing the turbo skill. A %p(7,13) on a power attack would decay into a p(3,7) and a p(4,6) losing the radioactive skill.
    - Dice with both Radioactive and Berserk skills making a berserk attack targeting a SINGLE die are first replaced with non-berserk dice with half their previous number of sides, rounding up, and then decay
    - Dice with both Radioactive and Morphing skills first morph into the size of the captured die, and then decay
    - Dice with both Radioactive and Doppelganger first decay, then each of the "decay products" are replaced by exact copies of the die they captured

* G : Rage - If a Rage die is captured, then the owner of the Rage Die adds a new die to their pool of the same size and ability of the Rage die that was taken, except that it loses the Rage ability. If a Rage Die participates in an Attack, it loses its Rage ability. IMPORTANT: Rage dice do not count for determining who goes first.
    - A Doppelganger die that captures a Rage die with a Power attack will retain Rage after it transforms

* r : Reserve - These are extra dice which may be brought into play part way through a game. Each time you lose a round you may choose another of your Reserve Dice; it will then be in play for all future rounds.

* \# : Rush - A Rush Die can perform a Rush Attack, in which it can capture two enemy dice with values that add up exactly to its value. However, Rush Dice are also vulnerable to the same kind of attack. Any die can make a Rush Attack if the target dice include at least one Rush Die.

* s : Shadow - These dice are normal in all respects, except that they cannot make Power Attacks. Instead, they make inverted Power Attacks, called "Shadow Attacks." To make a Shadow Attack, Use one of your Shadow Dice to capture one of your opponent's dice. The number showing on the die you capture must be greater than or equal to the number showing on your die, but within its range. For example, a shadow 10-sided die showing a 2 can capture a die showing any number from 2 to 10.  
    - Dice with both Shadow and Stinger skills can singly attack with any value from the min to the max of the die (making a shadow attack against a die whose value is greater than or equal to their own, or a skill attack against a die whose value is lower than or equal to their own).
    - Dice with both Shadow and Trip skills always determine their success or failure at Trip Attacking via a Power Attack.

* w : Slow - These dice are not counted for the purposes of initiative.

* z : Speed - These dice can also make Speed Attacks, which are the equivalent of inverted Skill Attacks. In a Speed Attack, one Speed Die can capture any number of dice which add up exactly to its value.  
    - Dice with both Berserk and Speed skills may choose to make either kind of attack.

* d : Stealth - These dice cannot perform any type of attack other than Multi-die Skill Attacks, meaning two or more dice participating in a Skill Attack. In addition, Stealth Dice cannot be captured by any attack other than a Multi-die Skill Attack.

* g : Stinger - When a Stinger Die participates in a Skill Attack, it can be used as any number between its minimum possible value and the value it currently shows. Thus, a normal die showing 4 and a Stinger Die showing 6 can make a Skill Attack on any die showing 5 through 10. Two Stinger Dice showing 10 can Skill Attack any die between 2 and 20. IMPORTANT: Stinger Dice do not count for determining who goes first.  
    - Dice with both Shadow and Stinger skills can singly attack with any value from the min to the max of the die (making a shadow attack against a die whose value is greater than or equal to their own, or a skill attack against a die whose value is lower than or equal to their own).

* ^ : Time and Space - If a Time and Space Die participates in an attack and rerolls an odd number, then the player will take another turn. If multiple Time and Space dice are rerolled and show odd, only one extra turn is given per reroll.
    - If a die with both the Jolt and TimeAndSpace skills rerolls to an odd number, it still only gives one extra turn.

* t : Trip - These dice can also make Trip Attacks. To make a Trip Attack, choose any one opposing die as the Target. Roll both the Trip Die and the Target, then compare the numbers they show. If the Trip Die now shows an equal or greater number than the Target, the Target is captured. Otherwise, the attack merely has the effect of re-rolling both dice. A Trip Attack is illegal if it has no chance of capturing (this is possible in the case of a Trip-1 attacking a Twin Die). IMPORTANT: Trip Dice do not count for determining who goes first.  
    - Dice with both Queer and Trip skills always determine their success or failure at Trip Attacking via a Power Attack.  
    - Dice with both Shadow and Trip skills always determine their success or failure at Trip Attacking via a Power Attack.

* ! : Turbo - After your starting roll, you may change the size of a Turbo Swing or Option die every time you roll it. Decide on a size first that is valid for the Swing or Option type, then roll the new die as usual.
    - If a Turbo Die is rerolled because it is the target of a Boom attack, then the size cannot be changed.
    - If a Turbo Die is rerolled because it is the target of a Trip attack, then the size cannot be changed.

* v : Value - These dice are not scored like normal dice. Instead, a Value Die is scored as if the number of sides it has is equal to the value that it is currently showing. If a Value Die is ever part of an attack, all dice that are captured become Value Dice (i.e. They are scored by the current value they are showing when they are captured, not by their size.)  
    - Dice with both Null and Value skills are Null.  
    - Dice with both Poison and Value skills are Poison dice that score based on the negative of their current value rather than on their number of sides.

* ` : Warrior - These are extra dice which may be brought into play during a round, by using one of them to a Skill Attack. Once a Warrior die is brought into play, it loses the Warrior skill for the rest of the round. After the round, the die regains the Warrior skill to start the next round. While they are out of play, Warrior dice are completely out of play: They aren\'t part of your starting dice, they don\'t count for initiative, they can\'t be attacked, none of their other skills can be used, etc. The only thing they can do is participate in a Skill attack. Only one Warrior Die may be used in any given Skill Attack, and that Skill Attack must include one or more dice that are already in play as well (i.e. you can\'t make a single-die Skill Attack with a Warrior die). The Warrior die adds its value to the Skill Attack. After the target die is captured, the Warrior loses the Warrior skill, any other skills on the die become active, and the former Warrior die is treated exactly like a regular die for the remainder of the round. Adding a Warrior die to a Skill Attack is always optional; even if you have no other legal attack, you can choose to pass rather than using a Warrior die, if you prefer.

* h : Weak - When a Weak Die rerolls for any reason, it first shrinks from its current size to the next smaller size in the list of "standard" die sizes (1, 2, 4, 6, 8, 10, 12, 16, 20, 30). 
    - Dice with both Fire and Weak skills do not shrink when firing, only when actually rolling.
    - Dice with both Berserk and Weak skills will first halve in size, and then shrink.