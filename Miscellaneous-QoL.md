Literally stuff that just makes no sense, but might come in handy in very few projects.

### Sporadic Messenger
For example, when the player is suffocating and you want to tell them they're suffocating. But you can't spam their chat every 0.5s they take damage. So you thought about some cooldowns for sending messages.
If you ever had such a thought, this is for you, cutie ❤️!

```java
// 3000ms = 3s of cooldown between messages.
final SporadicMessenger messenger = new SporadicMessenger(3000);
messenger.send(player, "Hey, you're suffocating!");
```

And now they will only receive the messages with 3s between them. Their chat is no longer spammed!