# Flavonomics

Flavour data for ingredients, plus what top restaurants and bars pair on their menus.

This plugin pairs the Flavonomics skill with the Flavonomics MCP connector. The connector gives Claude the tools. The skill tells Claude which tool fits each kind of question and how to report what comes back.

## What you can ask

- What pairs well with an ingredient, and why two ingredients work together
- What an ingredient tastes like, across 120 flavour notes and 10 taste scores
- How ingredients compare, which ones taste alike, and how a list ranks on one note or taste
- What top restaurants and bars pair on their menus, by ingredient, city or country
- Which ingredients appear together in home-cooking recipes, overall or within one cuisine
- With Studio access switched on in your Flavonomics account, your own drinks, dishes, trials and tastings

## Where the figures come from

Flavonomics keeps three sources apart, and Claude says which one a figure comes from:

- **The Labs** read real menus. The Restaurant Lab reads dishes from top restaurants and the Bar Lab reads cocktails from top bars. They show what menus mention.
- **The recipe tools** read home-cooking recipes.
- **The Studio** is your own private development work.

## What is in the plugin

- `skills/flavonomics/SKILL.md`: instructions for Claude on using the Flavonomics tools
- `.mcp.json`: a reference to the remote Flavonomics MCP server at `https://www.flavonomics.com/mcp`

The plugin has no scripts, hooks or executables, and it runs nothing on your computer.

## Sign-in and data

Flavonomics is free to use: sign in with a Flavonomics account when Claude first connects.

The plugin talks to one service, the Flavonomics MCP server. Claude sends it the ingredient names and filters from your question. If you use the Studio, Claude also sends the recipe, brief or target you give for your own item. Claude shows you what it will save and asks before each save to your Studio.

## Links

- Documentation: [flavonomics.com/developer](https://flavonomics.com/developer)
- Support: [flavonomics.com/contact](https://flavonomics.com/contact)
- Privacy policy: [flavonomics.com/privacy-policy](https://flavonomics.com/privacy-policy)
