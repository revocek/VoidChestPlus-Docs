# Happy Hour

Happy Hour temporarily multiplies every VoidChest sale on the server.

## Start an event

```text
/vc event <multiplier> <minutes>
```

Example: double earnings for one hour:

```text
/vc event 2 60
```

Limits:

- multiplier: greater than `0`, maximum `100`
- duration: `1`–`10080` minutes (seven days)

## Stop the event

```text
/vc event stop
```

The start and stop are announced server-wide. Happy Hour stacks with the chest's sell rate, the owner's permission multiplier and their personal boost.

{% hint style="warning" %}
Happy Hour is held in memory. A server restart ends the event.
{% endhint %}
