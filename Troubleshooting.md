# Inventory dump

The miner provides a way to dump all of the operational inventory information into a file. This is the most often used to troubleshoot issues that appear account-specific. The dump is done from the point of view of your account, which means it includes information such as:

- The linking status of your Twitch account to all campaigns  
- The drop progress you've made in each campaign  
- A list of drops you've recently claimed  

The dump is anonymized and stripped from sensitive data during creation, which means it does not contain your username, user ID, or any information that'd let someone else access your account, making it safe to upload publicly for inspection. This is usually only needed when reporting an issue in the repository, and you'd be asked to provide one.

Please note that Github may prevent you from uploading the dump file directly - if that happens, simply use a compression tool (ex. [7Zip](https://www.7-zip.org/)) to compress the file first, and it should work.

## Creating an inventory dump

To create the dump, you'll need to run the miner with the `--dump` argument to it. This can be done in one of two ways:

- Universally from a console: When entering a command to run the miner, simply add the argument at the end of the command.  
- Via shortcut on Windows: You can create a shortcut to the miner, and then edit it so that it's start path includes the argument.  

When ran with that option, the miner should open as usual, load in the inventory state, and then automatically close afterwards. Once that happens, you should be able to find a `dump.dat` file in the miner's folder, for you to upload.

# Clean reconnect

A campaign that was previously linked may sometimes become unlinked after some time. You may also get unexpected errors during the linking process too. The usual cause of this is outdated or stale authorization/login information. The solution is to simply refresh the login information, by logging out and back into your Twitch account, as well as the campaign's associated game account, possibly disconnecting the accounts beforehand. To do this in order:

- Disconnect the accounts. For Twitch, use [the Connections page](https://www.twitch.tv/settings/connections), find the affected game and click on "Disconnect". For the affected game, go to the game's designated account control panel, and try finding an account disconnect option there. Disconnecting at least one side is necessary, disconnecting both is recommended. If you're not able to disconnect both sides, you may run into re-linking errors later - just keep that in mind.  
- Log out of the accounts - for Twitch, mouse over your profile avatar in the top-right side of the page, and click on "Log Out" on the bottom of the popup list. For the affected game, you'll need to find a logout option somewhere on it's account management page. Ensure you're logged out by refreshing the page and/or restarting the browser - you should only see a non-logged-in state on both sides.  
- Initiate the linking - depending on the affected game, you now need to initiate the linking process again. Usually, it's done from the game account management page, so login into the game's page and click on "Connect to Twitch" there. You should be redirected to Twitch, and required to login there during the linking process. Alternatively, you can log into Twitch first, and then initiate the linking from [the Campaigns page](https://www.twitch.tv/drops/campaigns), logging into the game account during the process. Either of these two methods can be tried and used, and it only depends on the affected game.  
- Finish the linking process - if no errors come into play, you should be good to go, with both accounts (re)linked together.

Essentially, re-logging into each account first, before attempting to re-link, ensures fresh authorization tokens and no hidden errors will result in the process staying in an invalid state.