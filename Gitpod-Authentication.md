While using Gitpod, to prevent needing to log in every workspace, you can follow these steps in VS Code:

1. Ensure you are signed out of Codeium.

2. Uncheck the `Use Secret Storage` setting:

<img width="431" alt="image" src="https://github.com/Exafunction/codeium/assets/1908017/37316bf6-e070-4597-8589-6962a4c8efc1">

3. Log into Codeium.

4. Note the value of `apiKey` from `~/.codeium/config.json`.

5. Create two [environment variables:](https://gitpod.io/user/variables)
   - `CODEIUM_CONFIG_API_KEY` should be set to the value of `apiKey`.
   - `CODEIUM_CONFIG_NAME` can be set to anything.

6. Start a new Gitpod instance and it should work!

_Original instructions courtesy of Micha ([Discord message](https://discord.com/channels/1027685395649015980/1106566824398688416/1171746664017575947))_