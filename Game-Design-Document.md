# Factorial Escape

## Overview

Factorial Escape is an educational space-themed 2D video game in the escape room genre. 

The game plays within a large room of an abandoned space station, built by earthlings in the year 2200. The player has become trapped there after being forced to dock following an unexpected loss of fuel. Unbeknownst to the player, the space station was comissioned by a multibillionaire who had a passion for permutations. The player is now locked into the room until they've been sufficiently educated and tested in the use of factorials. 

To make matters worse, there's a countdown timer. If the time runs out, the player gets teleported to a section of the room where they must answer easy maths questions (not limited to permutations) to build time back up.  Whenever they have built back 2 minutes or more back on the clock, they can be teleported back to solve the main puzzles. Whenever time runs out again, they will be forced to repeat this process.

### Competition Values

Everything should be relatively easy to complete/collect/max-out given adequate time invested. However, minimum time taken should be highly variable depending on a player's performance. In other words, everyone can share the dream of being the best completionist or collector, but not the dream of being being the best speedrunner.

## The Inventory 

(Can hold up to 9 of each item)

### ⧗ Timer-based

* Timer Refiller [+⧗] (Common Reward) – Increments the countdown timer by 10 seconds.
* Timer Pause [!⧗] (Common Reward) – Pauses the countdown timer for 1 minute. You can look through problems; but can't do any actions to solve them.
* Timer Double [2⧗] (Rare Reward) – Doubles the current time of the countdown timer.

### ✵ Teleporter-based

* Teleporter Now [→✵] (Rare Reward) – Teleports you to the maths questions zone.
* Teleporter Break [!✵] (Rare Reward after 3 concepts completed) – Breaks the countdown activated teleporter. This has a side effect of increasing the artifical gravity, making the player move slower.
* Teleporter Repair [✚✵] (Common Reward only appearing when Teleporter is Broken) – Restore functionality to the countdown activated teleporter. The player can move normally again, in exchange for the negative of the teleporter.

### ⦿ Concept-based

* Concept Hint [?⦿] (Common Reward) – The player is given a hint roughly corresponding to the problem they are on.
* Concept Swap [⇆⦿] (Rare Reward after 4 concepts completed) – Swaps the questions for another concept's questions. E.g. one concept might be double factorials, while another's might be Pascal's triangle. You will still have to play through everything to earn a completion checkmark.
* Concept Expansion [⤨⦿] (Common Reward after beating the game) – Adds more challenging problems to each concept, that need to be completed to 100% the game.

### Notes

* Common Rewards are dropped 50% of the time if the conditions are met, but rare rewards are only dropped 10% of the time.
* Rewards are given when questions are completed witin a fast time, or without errors along the way.
* If the countdown timer is at its maximum, with all concepts complete, and 9 of each item, a special completion screen displays.

## Controls

* WASD/Arrow Keys for player movement.
* Number Keys for answers in the Maths Zone.
* Space Bar for action button.

## Game Modes

* Story Mode  – The regular escape room mode. The player will receive a 'time taken' measure each for 1. beating and 2. completing the story mode.
* Gauntlet Mode – Answer a large set of permutation-related problems (99) and receive 'score' and 'time taken' measures at the conclusion.
* Continuous Maths – Answer as many easy maths questions (caps at 999) as you can correctly. 1 incorrect answer will end the run. 'Score' and 'time taken' are recorded and displayed.
* Remix Mode – Complete interesting tangential challenges based on the main story mode. 'Score' and 'time taken' are recorded and displayed.

## Escape Room Birds-eye

![](https://jakilutra.files.wordpress.com/2023/11/img_0988-1.jpeg)

## Story Mode (In-Depth Example Plot)

### Puzzle 1: Intro to Permutations

As the player enters the large rooom, the door behind them closes. They are trapped.  A timer starts counting down from 10 minutes. On the centre of the floor, they see a large exclamation mark lit up on a square.

**[!]**

 Hesitantly, they approach the square. It remains lit up. Is it another trap? The player bravely walks onto the square. Further text appears. The text reads "Concept 1: An Intro to Permutations." Moments later, 3 squares light up on the floor. Each square has a different number, going from left-to-right: 1, 2, 3.

#### Part 1: Introducing Permutations

**[1][2][3]**

The player decides to walk on "1", followed by "2", and followed by "3". As they step on each square, they notice the numbers on them turn green. But when they step on the 4th Square, text appears: "1 permutation found, 5 remaining." The player tries a different order: "1, 3, 2". This time: "2 permutations found, 4 remaining." The player understands that they must exhaustively try all orderings of 1,2,3 to progress. So they attempt to do that, but part way through, they realize they've already stepped on 2 squares that will inevitably lead to a repeated ordering. They decide to go ahead and step on the final square, hoping they won't be punished. A red light just blinks for a second, but everything seems fine otherwise. They go on to complete the 6 permutations for 1, 2, 3. 

#### Part 2: Introducing Factorials

New text replacing the old appears: "Congratulations, player. Hopefully you understand the concept of permutations by now. I leave you with an equation."

The text was then replaced with:

"([1-3] = 3 choices) + ([1-2|1-3|2-3] = 2 choices) + ([1|2|3] = 1 choice) = 6 unique permutations"

with the centre tiles reading: "3! = 3 × 2 × 1 = 6"

**[3][!][=][3][×][2][×][1][=][6]**

The player quickly steps over each square in the equation in the hopes of progression. Before the next problem is sent to the player, a rotating object appears out of nowhere with the symbol "+⧗" on it. The player instinctively runs towards it. As they run into it, it disappears and reappears as a tiny dice-like object in their bag. They press down the face with the symbol "+⧗" on and then notice that the countdown timer, that was at 4 minutes, suddenly jumps back up to 4:10. The player deduces that this is a reward to earn up back 10 seconds on the timer and they can store it. 

#### Part 3: Changing the Elements

Meanwhile, a new instruction had already appeared: "Show me 2! (2 factorial) with the numbers I give you."

The numbers were:

**[5][7]**

The player was initially bemused, "what is the meaning of 5 and 7?", they thought. The player, however, eventually steps on 5 and 7, and then 7 and 5, realizing that it didn't matter what the numbers were, it was just about showing a 2! pattern. 

Another reward dropped. This time it was an object with a "?⦿" symbol on. The player put it away for now and concentrated on the next task.

#### Part 4: The Red Herring

The text read: "Well done, player, I will give you 5 numbers, you will give me 3!. Nothing Else."

The numbers that appeared:

**[1][3][5][7][9]**

The player wasn't sure how to interpret this, so they just walked from 1 to 9, and suddenly along the way, the a permutation was found  after only doing 1, 3, 5. They walked towards 7, but suddenly they saw a red light blink again. They had messed up. They remembered the "?⦿" item in their bag and decided to activate it, upon which it disappeared. Suddenly, some additional text appeared:

"To solve this problem, you have to only choose 3 numbers and do all the permutations with them, ignoring the other 2."

The player now understood two things: 1. The "?⦿" object gave hints to the player and 2. how to solve the problem. The player went on to finish the problem and received a [!⧗] item and another [+⧗] item.  

#### Part 5 & 6: Time to Think

Meanwhile, the next message was:

"Good. Now give me the answer to 4!. Is it 6, 16 or 24?"

**[6][16][24]**

Ignoring the message, the player immediately tried the [!⧗] item and noticed the countdown had stopped at 00:50. They saw a square with an arrow on towards the bottom of the room.

[6][16][24]

[→]

They stepped on it and now saw another question. "Great. Now how do we define 0! again? Is it 0 or 1?"

**[0][1]**

[←][→]

The player then stepped on the left arrow and it took them back. They realised this was an item to preview the problems. A separate timer had started and soon it reached 1 minute. At that moment, the countdown timer changed to 00:49. Soon, it would reach 0, and the player had no knowledge of what it will do...

Anyway, the player quickly stepped on 24, remembering 4! was 4 × 3 × 2 × 1.

This time the player got no rewards. "Why didn't I get any this time?", the player wondered.

They then had a guess at 0! and mistakenly went for 0, activating another red light briefly. They then went for 1, and got another [+⧗] item. They used the two of them in their bag, and regained 20 seconds; it was down at 00:30 and now back up to 00:50. How much more did they have to do???

#### Part 7: Factorial Division

The text read: "Let's do some division with factorials, what is 6!/3!?"

The possible answers: 

**[5!][4!][3!]**

The player was running out of time. They had to think fast. The player luckily realized that 6! = 6 × 5 × 4 × 3!. And 6 is 3!, so although one set of 3! is cancelled out if (5 × 4 × 3! × 3!) is divided 3!, that still leaves 5! essentially, which is the answer! The player rushes to 5! and receives a "2⧗" item. They were down to 25 seconds on the clock, so used it straight away, resulting in 50 seconds being back on the clock. The item doubles the countdown time.

#### Part 8: Factorial Addition

"What is 1! + 2! + 3! + 4!?"

**[33][66][99]** 

The player quickly remembered that 4! was 24, 3! was 6, 2! was 2 and 1! was 1. That meant the sum was 33. They stepped on 33 and this time got a "+⧗" item, which they immediately used to hang on in. After its use, the countdown timer read "00:30" (30 seconds) left.

#### Part 9: Factorial Subtraction

"What is 5! - (4! - 2! - 1!) ?"

**[33][66][99]**

This question was not good news for the player. They had to calculate 5!, then translate everything to numbers: 120 - (24 - 2 - 1). With about 5 seconds to go, they settled on 99 and raced to step on it.

"Congratulations Player! You have cleared the introduction to Permutations. Next is—"

Before the player could finish reading, the timer reached 0... Whas it all over?

### Puzzle-Break: The Maths Zone 

No, it wasn't over. The player was teleported to another section of the room, a room within the room. 

"For the punishment of the timer reaching 00:00, you must do arithmetic and basic maths questions to build the timer back up."

"2+3=?"
"1+7=?"

Additions, subtractions, multiplications, and divisions, they all came at the player for some 90 minutes as they hurried to type in the numbers on their keypad. 10 seconds were restored for each correct answer. The player could have returned after a minute maybe, but they wanted to build so much time up that they'd never have to return again. The clock read 99:99. What does it even mean to have the seconds not rollover? Well it doesn't roll over after 99  minutes is hit. The player teleported back (with a good brain age)!

### Puzzle 2: Behold the Combinations!

Now that the player was back in the main zone, they continued to read the message:

"Congratulations Player! You have cleared the introduction to Permutations. Next is Combinations! Proceed to the combination of the South and West directions, bordering the Maths Zone to trigger the start of the Combinations Concept."

The player found a screen there to boot up a program predictably called "Intro to Combinations".

#### Part 1: N Choose R

"Out of 4 numbers, choose 2."

**[1][2][3][4][5][6]**

The player realized that they had to stick with 4 numbers everytime they choose a combination. They picked the first 4, and went and picked 1 & 2. They had heard before that order doesn't matter in combinations, so they knew they didn't have to do 2 and then 1. They then went with 1 & 3, 1 & 4, 2 & 3, 2 & 4 and finally 3 & 4. Everything went well and they received a "2⧗", a timer double, something they really had no use for at this point.

#### Part 2: Pascal's Triangle

"Well done, player. Did you know there's a whole row which describes the subset you choose based on a larger set? The row is 1, 4, 6, 4, 1. It's the fourth row of a larger structure often called Pascal's triangle. Pascal's triangle holds all the binomial co-efficients, that is the co-efficients that arise from (a+b)^n. Two variables added together and raised to a nth power. 

If 6 was 4C2, what is 4C0?"

**[1][4][6]**

The player thought it must be like programming where 0 is the starting index, so they chose 1 and sure enough if it was right. They received no reward. "Not having much luck this time", they thought.

#### Part 3: Exploring Other Rows

"If Row 3 is '1, 3, 3, 1', Row 4 is '1, 4, 6, 4, 1,' and Row 5 is '1, 5, ?, ?, 5, 1', what is 5 Choose 3?"

**[6][10][14]**

The player realized that the two on a higher row (lower numbers) seemed to add to a number on a higher row. They then pieced together that 6 + 4 = 10 would logically correspond to 5C3. They stepped on the 10 square and this time got a "?⦿" reward.

#### Part 4: Binomial Formula

"Use this formula to help you: NCR = N! / (R! (N-R)!) where R and N-R are the integer complements making up N.

What is 10C6?"

**[70][140][210]**

The player plugged the numbers in: 10!/(6!×4!) = (10×9×8×7)/4! = 10×3×7 = 210. They stepped on 210 and received another "?⦿" reward.

### Puzzle 3: Allowing Repetition is Key

The text now read: "Congratulations on clearing another concept. Go to the Northeast corner to find another concept."

The player walked over to there and booted up the "Intro to Permutations with Repetition" concept.

#### Part 1: Permutations with Repetition

"For these permutations, I allow you to repeat. Repeat 2, twice."

**[0][0][0][1][1][1][1][2]**

The player did as instructed, stepping on 2 lots of 0 squares, followed by stepping on 2 lots of 1 squares. Their job was not done though, so they stepped on a 0 and a 1, and then a 1 and a 0 to cover every permutation. They were rewarded with a Timer Refiller (+⧗), which they used immediately and a Timer Pause (+⧗), which they stored.

#### Part 2: On/Off Switches

"There are 8 switches that can turn on and off. What would the total number of permutations of on/off be?"

**[16][256][65536]**

The player wasn't really concentrating and hurredly stepped on the 16 square. A red light flashed momentarily to indicate they were wrong. They then moved onto 256, the right answer. They eventually reasoned it to be 2^8. 

#### Part 3: The English Alphabet

"How many possible (legitimate or not) words can be generated with 4 letters A-Z?"

**[4^4][4^26][26^4]**

The player tried to relate the switches to this question. They realized the switch was the letter, something which could be in different states, and the amount of them (4) is what had to be the exponent. They stepped on the 26^4 square. They got another Timer Refiller (+⧗), which they again used straight away.

#### Part 4: Combinations with Repetition

"There's a formula for Combinations with Repetition also. It's (n+r-1)/(r!(n-1)!). In other words, r-1 is added to the n terms. Use it to solve 3C2 with repetitions allowed. Which is it equivalent to, with repetitions not allowed?"

**[3C2][4C2][5C2]**

The player took a while to process the problem, but they eventually realized that n+r-1 would have to be 3+2-1 = 4. With the denominator being adjusted equivalently, that should mean it's 4C2. The player steps on 4C2 and receives another Timer Pause [!⧗] item.

### Puzzle 4: Arise Partial Permutations

"Congratulations on clearing another concept. Head over to the Northwest corner this time to initiate your learning of partial permutations. Oh... and something has changed."

The player went there and triggered the loading of the concept.

#### Part 1: Intro to Partial Permutations

"Please choose 2 out of 3, but order matters."

**[1][2][3]**

The player realized this was similar to combinations, but in this case, they had to select 1,2 and 2,1; 2,3 and 3,2; and 1,3 and 3,1 instead of just the 3 combinations. The player received a new item! It had a  "!✵" on it. The player decided to activate it!

"Teleporter Offline. Increasing gravity levels."

"Oh no!", the player thought. The player struggled to move around as they looked at the next problem.

#### Part 2: N Permute R

"N!/(N-R)! is the formula for N Permute R. Notice how it's like the binomial formula, but the R! is missing. Now calculate 4P2 for me... I mean you."

**[8][12][24]**

The problem felt easy fortunately, so they ~~rushed~~ forced themself over slowly to the 12 square. They were rewarded with a "✚✵" item, which they used immediately. A message flashed up:

"Teleporter Restored. Resuming normal gravity levels."

"Thank you", the player said out loud.

#### Part 3: Multiplying NPR

"What does 8P2 × 6P2 × 4P2 × 2P2 equal?"

**[2][8][384]**

The player noticed how with two consecutive terms, the denominator cancels out with the numerator of the next: 8!/6! × 6!/4! × 4!/2! × 2!/0!. The player dashed to 8 and received a "→✵" reward. They used it immediately and got teleported to the maths zone. They didn't want to do any basic arithmetic or the like, so they just used the teleporter in the zone to teleport back. Onto the next problem.

#### Part 4: Multiplying a Combination. 

"What do I have to multiply to get 4P3 from 4C3?"

**[2!][3!][4!]**

The player was a bit puzzled at first, pun intended, but they thought back to the differences in the formulae. The binomial formula is divided by r! one more time than the permute one is. So to get back, we have to multiply by 3! in this case. The player walked to the 3! square and received a concept hint (?⦿).

### Puzzle 5: The Secrets of the Double Factorials

"A 4th concept cleared?! Magnificent! Head in the Southeast direction to learn about double factorials. Also, there's been another change."

The player raced there in excitement.

#### Part 1: An Introduction to !!

"If 7!! = 7 × 5 × 3 × 1, what do you think 6!! = ? Convert to a whole number."

**[6][48][720]**

The player guessed it was 6 × 4 × 2, which straight away looked liked it was the middle answer. They stepped over 48 and received a "⇆⦿" reward. They saved it in their bag for now.

#### Part 2: Explaining the Formula

"So essentially if a double factorial is odd, it only multiplies odd numbers; while if it's even, it only multiplies even numbers. The last number multiplied is 1 in the case of an odd one and 2 in the case of an even one. So what would 7!! × 6!! be?"

[6!][7!][8!]

The player realized they'd just act as two parts that multiply together and since 7 was the highest number, it had to be 7!. Once they stepped on the corresponding square, they received another ⇆⦿ reward.

#### Part 3: An Easy Challenge Or Not?.

"Construct 9!! by passing through the relevant numbers."

**[1][2][3][4][5][6][7][8][9]**

The player already knew this straight away, but they wanted to try out the ⇆⦿ item. They did so and found another question:

"What is the factorial of 1.5?"

"WTF?!", the player thought. They used the item again and returned to the easy challenge. 

They still had to be careful to hit the even numbers. Carefully, they stepped on 9, 7, 5, 3, 1. This time they  got a Timer Refiller (+⧗) as a reward.

#### Part 4: Multifactorials

"I know I introduced it as double factorials, but let's do triple factorials etc. They are called multifactorials. What is 9!!! ?"

**[27][162][729]**

The player realized it would be 9 × 6 × 3. Since 9 × 3 is 27, it had to be more than that. 6 × 20 is 120, 6 × 7 = 42, so the answer is 162. The player stepped on the 162 square and received another Timer Double (2⧗), as well as a Timer Refiller (+⧗).

"Congratulations player. You have cleared another concept. Report to the North to find the next concept."

### DLC Puzzle Concepts

* Multinomials
* Derangements
* Graph 1-factorizations
* Superfactorials & Hyperfactorials
* Stirling Numbers
* Gamma Function

### Game Designer Comments

* For the inventory, I really wanted a nice symmetry, like the 3×3 array that's resulted.
* For the double factorials, I was going to come up with more problems for them before jumping to multifactorials, but I couldn't really think of any problem I could verify the answer of easily.
* While I was familiar with all the concepts I expanded on, and they were basic, designing some of the problems actually helped bring clarity to my understanding of the concepts. 
* Some of the 'DLC' concepts I'm barely familiar with; although I think Multinomials, the generalization of binomials, is quite an easy concept to get across. I also have an interest in graph 1-factorizations because I have hosted lots of online tournaments, including doing round robin scheduling, which is one of the topics that comes up when you analyse them.