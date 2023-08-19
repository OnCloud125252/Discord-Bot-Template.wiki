# Deployment Options
- **[Deploy to Zeabur](#deploy-to-zeabur)**: You can quickly deploy your Discord bot on Zeabur using a provided badge.
- **[Manual Installation](#manually-install)**: You can manually install the template on your systems to have full control over the bot and customize it according to their specific needs.

# Deploy to [Zeabur](https://zeabur.com/)
You can quickly deploy your Discord bot on [Zeabur](https://zeabur.com/) using the following badge. Click on it to deploy!  

[![Deploy to Zeabur](https://zeabur.com/button.svg)](https://zeabur.com/templates/SKHTZA?referralCode=OnCloud125252)

If you choose to deploy your bot on Zeabur, you will get the basic features included in this template.  
> If you want to customize the bot, add your own commands, or explore advanced features, it is recommended to follow the "Manually Install" section. This will give you full control over the bot and allow you to tailor it according to your specific needs.

**Features included in this template:**
- **ChatGPT**: This bot comes with a ChatGPT feature that can read chat history and remember users' Discord names, enhancing the interaction experience.
- **Music Player**: Enjoy music playback with the built-in music player, providing entertainment to users in your Discord server.
- **Tic Tac Toe**: A fun and classic game of Tic Tac Toe is included, adding a playful element to your bot.
- **Auto-generated Help Command**: Help users navigate your bot's commands effortlessly with the auto-generated help command.
- **Error Logging**: Keep track of any unexpected errors efficiently with the integrated error logging feature.

# Manually install
## Requirements
- **Node.js** (version 16 or higher)
- **pnpm**  
    > **pnpm is the recommended package manager, but npm can still be used.**  
    > **You can install pnpm using `npm install -g pnpm`. For more installation option please visit [pnpm document](https://pnpm.io/installation).**

## Installation
1. Clone this repository
    ```bash
    git clone https://github.com/OnCloud125252/Discord-Bot-Template.git
    ```
2. Install dependencies
    ```bash
    pnpm install
    ```
    If you prefer to use `npm`, you can run `npm install` instead.
3. Set up `.env` file
    - Rename `.env-example` file in the project folder into `.env`.
    - Configure the following variables in `.env`:
        - **BOT_TOKEN**
        - **CLIENT_ID**
        - **MONGO_URI**
        - **OPEN_AI_KEY**
        - **ADMIN_USER_ID**
        - **HOST (Optional)**
        - **PORT (Optional)**
4. Configuring variables in `.env`  
    - Get your `BOT_TOKEN` by creating an application on [Discord Developer Portal](https://discord.com/developers/applications). Navigate to "OAuth2" => "General" on your application page to get the `CLIENT_ID`.  
    - Set up a MongoDB database with "chats", "guilds", and "logs" collections, and paste the connection URI into `MONGO_URI`.  
    - Obtain your `OPEN_AI_KEY` on the account section of [OpenAI API Platform](https://platform.openai.com/account/api-keys).  
    - The `ADMIN_USER_ID` should be the Discord user ID of the person who will handle error reports. Link their profile to the "Report error to admin" button in the bot.  
    ![image](https://github.com/OnCloud125252/Discordbot-Template/assets/75195127/bb20be48-5000-4383-a465-0164915c0052)
5. Run the bot
    You can use the following command to test the bot locally:
    ```bash
    npm start
    ```
    The terminal will output something like this if there aren't any error:  
    ![image](https://github.com/OnCloud125252/Discord-Bot-Template/assets/75195127/0745c434-97a4-4222-beda-22f654f9ec7d)

<br>
<br>
<h1 align="right">
    <a href="Invite-your-bot">
        Next <b>⇨</b>
        <br>
        Invite Your Bot
    </a>
</h1>