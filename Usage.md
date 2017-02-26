# Using Discord Spoiler Bot

This section will talk about basic usage of the bot and how you can configure some advanced features. For more information, see Configuration.

## Basic Usage

Create a file called `index.js` and put the following inside:

```javascript
'use strict';

const SpoilerBot = require('discord-spoiler-bot');

let config = {
    token: 'you_secret_token_here',
};

let bot = new SpoilerBot(config);
bot.connect();
```

Note the config object, it is required for Discord Spoiler Bot to work. Once you save the file, you can run your bot using Node.js:

```shell
$ node index.js
```

## Specifying channels spoiler bot should listen to

By default, spoiler bot listens to all channels. If you want spoiler bot to only listen to a couple of specific channels, add a `include` property to your config:

```javascript
let config = {
    token: 'you_secret_token_here',
    // List of channel IDs to listen to
    include: [
        '241271400869003265',
        '241512070854606848'
    ],
};
```

If instead you want the bot to listen to all channels but the ones you wish to exclude, add `exclude` array to you config:

```javascript
let config = {
    token: 'you_secret_token_here',
    // Bot will listen to all channels BUT the ones below
    exclude: [
        '241271400869003265',
        '241512070854606848'
    ],
};
```

Note: You cannot specify both `exclude` and `include` at the same time.

## Using external bot instance

If you follow the basic usage instructions above, spoiler bot will create a new `Client` instance from [discord.js](https://discord.js.org/) library. If you already have an instance of `Client` from discord.js or [discord.io](https://github.com/izy521/discord.io) libraries running and want to avoid duplicating the bot, you can pass the existing instance as `client` in the config object.

E.g. for discord.js:

```javascript
'use strict';

const Discord = require('discord.js');
const SpoilerBot = require('discord-spoiler-bot');

let client = new Discord.Client();
client.login('your_token_here');

let config = {
    client: client,
};

let bot = new SpoilerBot(config);
bot.connect();
```

Or for discord.io:

```javascript
'use strict';

const Discord = require('discord.io');
const SpoilerBot = require('discord-spoiler-bot');

let client = new Discord.Client({
    autorun: true,
    token: 'your_token_here'
});

let config = {
    client: client,
};

let bot = new SpoilerBot(config);
bot.connect();
```