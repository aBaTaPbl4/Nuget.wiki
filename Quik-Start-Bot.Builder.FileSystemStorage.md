In the Startup.cs file of you bot, replace MemoryStorage by the FileSystemStorage class creation.
The FileSystemStorage instance by default creates folder 'FileSystemStorage' in your's bot application directory. Bot state data will be stored to that folder. Also, you can pass your own data directory location to the constructor.

Example:
`             ...`
                `IStorage dataStore = CreateStorage(botConfig);`

                `var conversationState = new ConversationState(dataStore);`
                `options.State.Add(conversationState);`

                `var userState = new UserState(dataStore);`
                `options.State.Add(userState);`
            `});`


`        private IStorage CreateStorage(BotConfiguration botConfig)`
        `{`
            `if (Program.IsDebugBot())`
            `{`
                `_log.Info("Memory storage created");`
                `return new MemoryStorage();`
            `}`
            `else`
            `{`
                `_log.Info("File system storage created");`
                `return new FileSystemStorage();`
            `}`
        `}`