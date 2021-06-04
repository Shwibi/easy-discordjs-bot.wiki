# Arguments (args) in commands
In the `Cmd` class, you can pass in some args (as an array of strings) which are required for using the command. Currently, they are all compulsory and any args you pass in will be treated as required. So when the command is called and the arg is not mentioned, the bot will not run further code. \

## Passing Arguments
You can pass arguments in the command as follows:
```
const easyDjs = require("easy-discordjs-bot");
function callback(message, args) {

  const {name, type} = args;
  message.reply(`${name}, type of sports preferred: ${type}`);

};
const Command = new easyDjs.Cmd("sport", ["name", "type"], callback);
easyDjs.Create(token, "?", [Command], (err) => {
  if(err) console.log(err);
};
```

## Callback args

The args will be returned in the form of objects, with the keys being the values of args passed in. If you use common sense, you can see that args ***CANNOT*** have spaces. Neither can the command name. \
So, in the above example, the `args` in the callback will be of the following structure:
```
{
  name: "value provided by user who used the command",
  type: "value provided by user who used the command"
}
```

## Mentioning Users

You can also ask for user mentions in args. (v1.0.4-alpha^) \
___Currently, this feature is in alpha phase and might not work properly. Beware.___ 

To get a user mention, you can use the `@` keyword. So, when passing an argument, phrase it as "@whatever_value_here" \
In the callback, it will return a GuildMember class instance of the user, so you can perform all your functions on it as needed.

## Mentioning Channels

You can also ask for user mentions in args. (v1.0.4-alpha^) \
___Currently, this feature is in alpha phase and might not work properly. Beware.___ 

To get a channel mention, you can use the `#` keyword. So, when passing an argument, phrase it as "@whatever_value_here" \
In the callback, it will return a GuildChannel class instance of the channel, so you can perform all your functions on it as needed.

## Multiple users

You can also ask for multiple mentions in args. (v1.0.4-alpha.2^) \
___Currently, this feature is in alpha phase and might not work properly. Beware.___ 

Just include as many args as you want, and you can have any combination! For example:
```
args = ["money", "@sender", "@receiver", "#logs", "@admin"]
```
All of these args will be called back in that order. Well, not really. You will have to check for each one if it is correct because discord arranges the message mentions by the order of their ids. A fix for this will be added *soon*.