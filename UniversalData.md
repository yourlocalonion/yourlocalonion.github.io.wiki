# UniversalData
a simple ftp-like data exchanger thingy.
features: get and set

## Planned
- [ ] Autoinstaller
- [ ] Update, Rename
- [ ] Delete, Move
- [ ] 3+ drive support
- [ ] Actually make passwords work
- [ ] Groups (multiple files)
- [ ] File Encryption

## Downloads
* [Server](https://pastebin.com/ktth43Ev)
`pastebin get ktth43Ev UDServer`
* [Client](https://pastebin.com/6N2wnG1D)
`pastebin get 6N2wnG1D UDClient`
* [Test/Sample Program](https://pastebin.com/APBf5aVG)
`pastebin get APBf5aVG UDTest`

(autoinstaller coming soon)

## Installation
First get 2 computers, one for the client and for the server.
The server setup goes like this: Your computer as the center, A modem (any type but recommended ender) ontop, A Monitor (any size) at the side, and a wired modem connected to 3 disk drives. (3+ drive support coming soon)

It should look something like this: 

![javaw_i1VygAleN9](https://github.com/yourlocalonion/yourlocalonion.github.io/assets/110649288/3f26447f-d3b2-4b67-85e7-b32c5d2d6ca7)
![javaw_egZYBPdef9](https://github.com/yourlocalonion/yourlocalonion.github.io/assets/110649288/c70ee30d-d400-4278-bf14-24a7d1044677)

The client setup is more simpler, Simply a computer and a modem.

## Getting and Setting

The channels used for the communication between the 2 are 155 (server) and 23 (client(s)). **Multiple clients can be on ch 233 but no more than one server can be on ch 155!**

To use the client, we have to require it first.
`local client = require("UDClient")`\
Sending files to the server is done through the `client.FTPsend` function, this sends a `FTP_SET` request.\
It requires 1 argument: filepath. _(and password but it does nothing for now)_

Example:
```lua
local client = require("UDClient")
client.FTPsend("data.txt")
```

Getting files is a bit more complicated, It is done through the `client.FTPget` function. This sends a `FTP_GET` request.\
The data recieved is a table, of which the format is: `{"DATA", [filename], {[data]}}`
It requires 1 argument: filename. _(also has a password arg and it also does nothing)_

Example:
```lua
local client = require("UDClient")
client.FTPget("data.txt")
```

Now by itself it does nothing ~~(jus like me frfr)~~, you have to _parse_ it.

Example:
```lua
while true do
    local idk, side, senderch, replych, message = os.pullEvent("modem_message")
    if message[1] == "DATA" then
        local file = fs.open(message[2], "w")
        for i, line in pairs(message[3]) do
            file.writeLine(line)
        end
        file.close()
        client.FTPconfirm(message[2])
    end
end
```

You might've noticed the `client.FTPconfirm(message[2])` and probably said: "What the hell is that?". It sends a confirmation to the server that you did recieve the file. It has only one argument: filename, which is always the 2nd value in the returned value.