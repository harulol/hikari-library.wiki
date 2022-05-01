Literally stuff that just makes no sense, but might come in handy in very few projects.

## Sporadic Messenger
For example, when the player is suffocating and you want to tell them they're suffocating. But you can't spam their chat every 0.5s they take damage. So you thought about some cooldowns for sending messages.
If you ever had such a thought, this is for you, cutie ❤️!

```java
// 3000ms = 3s of cooldown between messages.
final SporadicMessenger messenger = new SporadicMessenger(3000);
messenger.send(player, "Hey, you're suffocating!");
```

And now they will only receive the messages with 3s between them. Their chat is no longer spammed!

## Progressions
Ever wanted to have like an XP levelling system where Level 1 costs 20 more XP, level 2 costs 40 more XP, and so on?
Well this is a concept in mathematics called a progression, commonly **Arithmetic** progressions, **Geometric** progressions and **Harmonic** progressions.

Here are the differences between the progressions, draw conclusions yourself:
- Arithmetic: `1, 2, 3, 4, 5, 6, 7, 8, 9, 10,...` with common difference = `1`
- Geometric: `1, 2, 4, 8, 16, 32, 64, 128,...` with common ratio = `2`
- Harmonic: `1, 1/2, 1/3, 1/4, 1/5, 1/6,...` with common difference = `1` (reverse of arithmetic)

And now, here's how to implement it:
```java
// The constructor is (start, step). 
// Progressions are 1-indexed.
// This progression will look like this:
// 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024,...
final Progression progression = new GeometricProgression(2, 2);

// Retrieve the terms of the progression.
progression.getTerm(1); // -> 2
progression.getTerm(5); // -> 32

// Retrieve the index of the closest term in the progression.
progression.getNthTerm(32); // -> 5
progression.getNthTerm(1022); // -> 9
```

