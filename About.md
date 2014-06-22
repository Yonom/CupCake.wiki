CupCake is a collection of libraries and tools that allow you to write bots for the game Everybody Edits with ease. It removes the many complicated and tiring steps required to make even the most simple bots! With CupCake, you can setup a bot in less than 5 minutes, and spend the rest of your time actually creating useful stuff.

- [Getting Started](Home)
- [Collaborators](Collaborators)

# CupCake vs. traditional bots
### Traditional bots
**Developers:**
- For each bot, you need to create a new GUI for logging in, adding moderators, etc...
- You need to remember dozens of message types and their arguments.
- You must parse the world data, and keep it updated
- You must keep track of players, their locations, etc.
- If a message in EE is updated, you have to search through all your code to find the right line to replace.
- Your bot is not prune to block skipping (too fast upload)

_Note: These are common problems that most EE bots suffer from. Some bots might have solved a few of these problems._

**Users:**
- Bots that you have downloaded break from time to time as EE gets updated.
- Most bots store your passwords in plain text. Even if you trust a bot, other programs can steal your data.
- You can not combine the functionality of two bots. Each bot you use must join the room using its own account.
- Each bot consists of 2-3 files, making it hard for you to manage your bots easily.

### CupCake
**Developers:**
- An elegant UI does the tasks of logging in, saving the settings and joining the room.
  - When you have an idea for a bot, you just want to jump in and start programming the actual bot right away.
- Built in ranks system (Admin, Moderator, Banned, ...)
- CupCake contains a huge API containing every single feature EE has. From pressing keys to uploading blocks.
  - Even if EE gets updated, we do our best to make sure old bots work with the newer API
- CupCake parses the world data for you! It supports all blocks types (Coin doors, portals, etc.)
- CupCake keeps track of all players (and their state) for you. 
- The UploadService of CupCake takes care of uploading blocks with delay and makes sure no block is missed.

**Users:**
- CupCake automatically updates itself. Older bots keep working with the latest version!
- Your passwords are stored encrypted. Bots do not get direct access to them!
- You choose which bots you want to activate when you join a room. You can have as many as you want enabled, all running on a single account.
- Most bots contain a single .dll file and that is the actual bot logic.

# Additional features
- APIs for common tasks such as parsing commands
- Database support for settings (including ranks) (SQLite, MySQL)
- Split your bots functionality using plugin parts
- Separated GUI and actual bot programs. Connect to a remote computer running CupCake and manage the bots it is running remotely!
