# Deploy to [Zeabur](https://zeabur.com/)
You can quickly deploy your Discord bot on [Zeabur](https://zeabur.com/) using the following badge. Click on it to deploy!  

[![Deploy to Zeabur](https://zeabur.com/button.svg)](https://zeabur.com/templates/SKHTZA?referralCode=OnCloud125252)

# Manually install
This guide will walk you through the steps to get your Discord bot up and running in no time.  
***Happy coding!***

## Requirements
- **Node.js** (version 16 or higher)
- **pnpm**  
    Note: pnpm is the recommended package manager, but npm can still be used.  
    You can install pnpm using `npm install -g pnpm`. For more installation option please visit [pnpm document](https://pnpm.io/installation).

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
