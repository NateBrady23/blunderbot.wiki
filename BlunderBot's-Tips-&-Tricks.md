# Tips and Tricks


#### There's an existing command that I want users to pay channel points for. Example would be the `!chat` command. How can I do this without changing code?

Since the `!chat` command is in the `src/commands` directory, anyone can use it. There are two ways you could make it accessible only by yourself and then add it to the channel points config.

- You could add it to the `userRestrictedCommands` like:

```ts
userRestrictedCommands: {
  chat: ['myStreamerName']
}
```

Or you could copy the command into the `src/command-overrides/owner-commands` directory. I would only do this if you play on editing the command, though, since you would no longer be tracking changes.

After you do this, now you can create a new `customRewardsCommands` entry:

```ts
customRewardCommands: {
  'Chat with Me': ['!chat {message}']
}
```