### When?
Usually, you'd register a `Listener` to the server with your methods annotated with `@EventHandler`. But sometimes, you need a way to quickly register a listener for a specific event for only a few seconds, or for it to be used a few times, this is when you can use event subscriptions.

### Examples
Take an example: I want to register a `ProjectileLaunchEvent` and cancel the arrow's critical status twice, then unregister itself. There will be 3 ways to do this, first one being traditional `@EventHandler`s, 2nd one being event subscriptions and finally Kotlin's special DSLs for event subscriptions.

<details>
<summary>Native Bukkit</summary>

```java
public class ProjectileListener implements Listener {
    private int count = 0;

    public ProjectileListener(final JavaPlugin plugin) {
        plugin.getServer().getPluginManager().registerEvents(this, plugin);
    }
    
    @EventHandler(priority = EventPriority.HIGH, ignoreCancelled = true)
    public void onProjectileLaunch(final ProjectileLaunchEvent event) {
        if(count == 2) {
            HandlerList.unregisterAll(this);
            return;
        }        

        if(event.getEntity() instanceof Arrow) {
            ((Arrow) event.getEntity()).setCritical(false);
            count++;
        }
    }
}
```

Pretty simple, right?
</details>

<details>
<summary>Event Subscriptions</summary>

```java
Events.newSubscription(ProjectileLaunchEvent.class)
    .priority(EventPriority.HIGH)
    .ignoreCancelled()
    .expiresAfterInvocations(2)
    .filter(e -> e.getEntity() instanceof Arrow)
    .handler(e -> ((Arrow) e.getEntity()).setCritical(false))
    .build(plugin);
```

Pretty nice and short!
</details>

<details>
<summary>Kotlin DSL</summary>

```kotlin
subscribe<ProjectileLaunchEvent> {
    options {
        priority.set(EventPriority.HIGH)
        ignoreCancelled
        invocations.set(2)
    }
    filter { event.entity is Arrow }
    action { (event.entity as Arrow).critical = false } 
    plugin.set(pluginInstance);
}
```

Also as clean and neat!
</details>