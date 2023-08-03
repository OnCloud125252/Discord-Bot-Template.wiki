This comprehensive guide will walk you through the process of creating your first command for your Discord bot using modern slash commands.  
Slash commands offer a user-friendly way to interact with your bot and allow you to provide a seamless experience for your users.  
In this section, we'll cover the basic structure of a slash command, including how to define the command's name, description, options, and subcommands.
Additionally, you'll learn how to handle the user input and execute the desired actions. Let's get started!

# Learning Command structure
In the Discordbot Template, we use modern slash commands to enable a user-friendly and intuitive interaction with your bot. To create your first command, you'll work with two crucial sections: the **Command Builder** and the **Command Handler**.  

This is the basic command structure:
```js
import { SlashCommandBuilder } from "discord.js";


export default {
    // Command Builder
    data: new SlashCommandBuilder()
        .setName()
        .setDescription(),
        // Additional options and subcommands can be declared here

    // Command Handler
    async execute({ client, interaction, version }) {
        // Your command's logic goes here
    }
};
```

## Command Builder
The Command Builder section is where you define your command's properties. Using the provided `SlashCommandBuilder` from the "discord.js" library, you can set the name and description of your command. At a minimum, every slash command should have a unique name and a description to let users know what it does. Moreover, you can also add options and subcommands to enhance the functionality and versatility of your command.

## Command Handler
The Command Handler section is where you handle user input and execute the desired actions. When a user interacts with your command, all the input will be passed to the `execute` function within the command's module. This function receives three parameters: `client` (the Discord bot client), `interaction` (an object containing the user's input and other information), and `version` (the version in your package.json file). Within the execute function, you can define the logic and actions to perform based on the user's input.

# Building a Coin Flip Command
This guide will show you the step-by-step process of building a Coin Flip command for your Discord bot. The Coin Flip command allows users to flip a virtual coin and receive the result (either "Heads" or "Tails") as a response from the bot. We'll start by setting up the command structure, defining its name and description, and then move on to implementing the Command Handler to handle user input and execute the coin flip logic.

## 1. Create Command File
Create a new file within the `SlashCommands/commands` directory and name it `coinflip.js`.

## 2. Create Command Builder
Open the file and set up the command structure using the `SlashCommandBuilder` from "discord.js":
```js
import { SlashCommandBuilder } from "discord.js";


export default {
    data: new SlashCommandBuilder()
        .setName("coinflip")
        .setDescription("Flip a virtual coin to get 'Heads' or 'Tails'.")
};
```

## 3. Create Command Handler
Within the `coinflip.js` file, implement the Command Handler to handle user input and execute the coin flip logic. When a user interacts with the `/coinflip` command, the bot will generate a random result (either "Heads" or "Tails") and respond to the user.
```js
import { SlashCommandBuilder } from "discord.js";


export default {
    data: new SlashCommandBuilder()
        .setName("coinflip")
        .setDescription("Flip a virtual coin to get 'Heads' or 'Tails'."),

    async execute({ interaction }) { // You can delete client and version since we don't need them
        // Execute the coin flip logic
        const result = Math.random() < 0.5 ? "Heads" : "Tails";

        // Respond to the user
        await interaction.reply(`You got: ${result}`);
    },
};
```

## 4. Test Your Command
Start your bot using the `npm start` command in your terminal and wait for the slash commands to load. Go to the server where your bot is located and type `/coinflip` in any text channel. If everything is set up correctly, your bot should reply with something like this:  
![image](https://github.com/OnCloud125252/Discord-Bot-Template/assets/75195127/0400dc9f-17f4-4477-9e1c-edc202bc3fa7)

# Customization
Feel free to customize the coin flip command according to your preferences. You can add options to allow users to flip multiple coins at once or provide additional information with the response. For example, we can add an option to flip multiple coins at once:
```js
import { SlashCommandBuilder } from "discord.js";


export default {
    data: new SlashCommandBuilder()
        .setName("coinflip")
        .setDescription("Flip a virtual coin to get 'Heads' or 'Tails'.")
        .addIntegerOption(option => option // Add an integer option which allow user to decide how many coins will be fliped
            .setName("coins")
            .setDescription("Decides how many coins to flip")
            .setRequired(false) // Optional, set to true if you want this option to be required
        ),

    async execute({ interaction }) {
        const numberOfCoins = interaction.options.getInteger("coins") || 1; // If no coins were input or input is 0, set numberOfCoins to 1

        // Execute the coin flip logic for the given number of coins
        const results = [];
        for (let i = 0; i < numberOfCoins; i++) {
            results.push(Math.random() < 0.5 ? "Heads" : "Tails");
        }

        // Respond to the user with the results
        const response = results.length === 1 ? results[0] : results.join(", ");
        await interaction.reply(`You got: ${response}`);
    },
};
```

Go to the server where your bot is located and type `/coinflip <number>` in any text channel.  
![image](https://github.com/OnCloud125252/Discord-Bot-Template/assets/75195127/da6aa7b0-f7dd-45bf-b8fc-022445edd857)  
If everything is set up correctly, your bot should reply with something like this:  
![image](https://github.com/OnCloud125252/Discord-Bot-Template/assets/75195127/62cc0c0d-bb97-47e8-8c0c-f55e24466420)

---

For more details of command builder, please visit the official [Creating Slash Commands Guide](https://discordjs.guide/creating-your-bot/slash-commands.html#creating-slash-commands).  
If you want t build a more advanced command such as adding options, please visit the [Advanced Command Creation Guide](https://discordjs.guide/slash-commands/advanced-creation.html#advanced-command-creation).