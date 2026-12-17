---
title: "Passing data between ink and the runtime"
layout: lesson
---

External functions let ink send values to the host and receive a result. The host can also read or set Ink variables directly, so the two sides can share ongoing story state.

### Pass arguments and return a value

Arguments go inside the parentheses when ink calls an external function. The host function receives them in the same order. If the host function returns a value, ink can use it in a condition, calculation, or line of text:

```ink
EXTERNAL get_item_count(item_name)
EXTERNAL add_coins(amount)

VAR coins_found = 0

-> Treasure

=== Treasure ===
~ temp keys_found = get_item_count("brass_key")

{keys_found > 0:
    The key opens the chest.
    ~ add_coins(10)
    ~ coins_found = 10
- else:
    The chest remains locked.
}
You found {coins_found} coins.
-> END
```

`get_item_count` receives a string and returns a number for ink to store in `keys_found`. `add_coins` receives a number and lets the game update its own score or wallet. An external function can return a value, perform an action, or do both.

For example, the C# host could bind those names to game methods:

```csharp
story.BindExternalFunction("get_item_count", (string itemName) =>
{
    return inventory.CountOf(itemName);
});

story.BindExternalFunction("add_coins", (int amount) =>
{
    wallet.Add(amount);
});
```

`CountOf` and `Add` stand for methods supplied by your game. The important part is that the binding accepts the same argument type ink passes, and returns a value when the story expects one.

### Send state from the host to ink

The game can set a declared Ink variable through the runtime API. For example, ink can declare:

```ink
VAR player_health = 100
```

The host can then update or read that variable. In the C# Ink runtime:

```csharp
story.variablesState["player_health"] = currentHealth;

int healthForGame = (int)story.variablesState["player_health"];
```

This is useful when the game already owns a value such as health, relationship points, or difficulty. You can also use an external function when the story needs a fresh answer at a particular moment, such as asking whether the player currently has an item.

### Choose the right direction

Use function arguments when ink is providing details for a game action, such as the name of a sound to play. Use a return value when ink needs an immediate answer from the game. Use shared Ink variables when the game and story need to read or update ongoing state.

## What the player sees

The player sees the prose produced using the data, not the function calls themselves. The game can keep its own state while returning only the information the story needs.

## When to use this

Use arguments and return values for a specific exchange between ink and the host. Use shared variables for state that needs to remain available across multiple lines or story sections.

## Lesson navigation

**Previous:** [Declaring external functions]({{ site.baseurl }}/chapters/10/declaring-external-functions/)<br>
**Chapter topics:** [Chapter 10 topic index]({{ site.baseurl }}/chapters/10/)<br>
**Next:** [External actions and safe queries]({{ site.baseurl }}/chapters/10/external-actions/)
