Here's a proposed die model; note that this has not been agreed upon, or implemented. I just like the idea of trying to define a die flexibly enough that we can implement most (if not all) of the non-standard things people think of (like dice that are decks of cards, dice that are unfairly weighted coins, etc).

In Button Men, a die is an object with the following attributes:

* description: A natural language description of the type of die this is
* skills: A list of what skills the die has
* point-value: A numerical value representing how many points the die is worth
* showing-value: A numerical value representing what number the die is currently showing
* rolls: A list of numerical values representing a number that the die can show when it rolled

So, a regular six-sided die showing 4 would be:

* description: Six-sided die
* skills: None
* point-value: 6
* showing-value: 4
* rolls: 1,2,3,4,5,6

A Twin (4,4) die showing 3 would be:

* description: Twin die with two dice (2 x four-sided)
* skills: None
* point-value: 8
* showing-value: 3
* rolls: 2,3,3,4,4,4,5,5,5,5,6,6,6,7,7,8

A Twin (1,2,2) showing 4 would be:

* description: Twin die with three dice (1 x one-sided, 2 x two-sided)
* skills: None
* point-value: 5
* showing-value: 3
* rolls: 3,4,4,5,5

An eight-sided die numbered with the Fibonacci sequence:

* description: Eight-sided Fibonacci die
* skills: None
* point-value: 12
* showing-value: 3
* rolls: 1,1,2,3,5,8,13,21

A NineCard die (a deck of cards with nine cards numbered one through four, with 3 x one, 3 x two, 2 x three, and 1 x four) with the Deck skill (once a value is rolled, that value is removed from the rolls list until the rolls list is empty):

* description: TenCard die
* skills: Deck
* point-value: 3
* showing-value: 2
* rolls: 1,1,1,2,2,2,3,3,4

The point value of a normal die is its average showing-value, times two, minus one, so I've used that to come up with point values for these other hypothetical weird dice, but there's nothing magical about it, and dice can in general have an arbitrary point value if we want that for some reason.

A zero-sided die:

* description: Zero-sided die
* skills: None
* point-value: 0
* showing-value: 0
* rolls: 0

This is a die that's always showing zero, and isn't worth any points.

An alternative interpretation of what a "zero-sided die" should mean:

* description: Zero-sided die ("Undefined" variant)
* skills: None
* point-value: 0
* showing-value: Undefined
* rolls: Undefined

This is a die that always shows "Undefined", a special value that isn't a number, and is thus inferior to all other values for all purposes. It's not lower than any other value (so it doesn't help with initiative, and can't be targeted by a Power Attack), it's not higher than any other value (so it can't be used to make a Power Attack, or be the target of a Shadow Attack), you can't add another value to it (so it can't be used in a Skill Attack), no other value is equal to it (so it can't be the target of a Skill Attack), etc.

Note that the point-values and showing-values don't necessarily have to be integers. You can also represent non-integer numbers of sides by creating a list with repeated elements, e.g. if you wanted a 3.5-sided die that had a 1/3.5 chance of rolling a 1, a 1/3.5 chance of rolling a 2, a 1/3.5 chance of rolling a 3, and a .5/3.5 chance of rolling a 3.5, that would just be

* description: Three-and-a-half sided die
* skills: None
* point-value: 3.428571
* showing-value: 2
* rolls: 1,1,2,2,3,3,3.5

Weird, but not fundamentally broken.