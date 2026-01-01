## I launched the application but a black window popped up and then disappeared
### 1.0.0
This means that the program ran into a problem and didn't successfully start, to be able to grab the error log, please make sure to run the program within a terminal/command prompt window, this allows us to assist you should you be unable to resolve your issue through the troubleshooting page.
### 1.0.1 and later
Newer versions of Local GPSS should show you what error occurred and shouldn't automatically exit, you can then copy the error log if getting assistance.

### 2.0.0 and later
A built in troubleshooter wizard is now provided when running in CLI mode, it'll go through your configuration to help fix common issues.

## I updated my appsettings.json but now the server won't start
### 1.0.0
Make sure that your JSON isn't malformed, use https://jsonlint.com/ to validate the JSON, and correct any issues within it.
### 1.0.1 and later
appsettings.json is no longer used, and instead a new config file `local-gpss.json` will be created after going through the setup wizard the first time you run it.
### 2.0.0 and later
`local-gpss.json` is no longer used and is replaced with `config.json`, the set-up wizard will create this for you, if you are using Docker, you will need to create one yourself.

## I get permission denied with my port
### 1.0.0
Ports from 1-1024 are restricted ports on Unix systems (Linux and Mac), and will likely need to be run using the root account, this is **STRONGLY** not recommended, and you should just select a higher port (you probably tried to use port 80 but that's a restricted port).

I'm not certain if this occurs on Windows as well, but just to be on the safe side, always use a higher port than the first 1024.

### 1.0.1 and later
The setup wizard will help you avoid this by checking to see if the port you choose can actually be used. It will also be checked each time it starts up and will prompt you to change it if it cannot be used. 

## I changed my appsettings.json but it's still using `localhost:5000`
### 1.0.0
Make sure the appsettings.json's format is similar to this

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Kestrel": {
    "Endpoints": {
      "Http": {
        "Url": "http://0.0.0.0:8080"
      }
    }
  }
}
```
(Do not put `Kestrel` under logging, it must be on the root level)

If the format is correct, then make sure it is located within the same directory that you are running the server from, in Linux/Mac, you can use `pwd` to print your current working directory, if the printed directory does not contain the appsettings.json, then the server will not be able to see it and will use defaults, on windows you can use `cd` without any arguments and it should show you your current directory.
### 1.0.1 and later
appsettings.json is no longer used, the setup wizard will help you avoid this issue.

## It's listening on 0.0.0.0:<PORT> but PKSM still can't communicate with it
### 1.0.0
There's a possibility your firewall may be blocking the port, please use Google and look for how to add an allow rule to the firewall based on what your operating system is.

It's also possible you may have entered the wrong IP into PKSM, please verify it before trying to mess with your firewall.
### 1.0.1 and later
Program will now bind to an actual IP address instead of all IP addresses (0.0.0.0), but the firewall information remains the same

Also, your 3DS and Server must be on the same network, if they are not (say you have two different routers), then it will not work. You're welcome to try however, but good luck with the [double NAT](https://www.youtube.com/watch?v=sXr26keSzOY)

Essentially you want your network to be like this:

![image](https://github.com/user-attachments/assets/1099f3f3-e759-4351-a04a-ac637424f84f)


However, you can also get away with this:

![image](https://github.com/user-attachments/assets/5b9a21a0-a595-41c1-94ac-bcf83b4d81f1)

But it won't work if your network is like this:

![image](https://github.com/user-attachments/assets/229051d6-3c69-4918-b69a-7b7f6736d13e)

If this is your setup, then it won't work without special routing set-up, which is more advanced and complicated than the average user likely is used to and willing to put up with.

## I get some weird error about https
### 1.0.0
When you're configuring the URLs, make sure you use `HTTP` and not `HTTPS`. This means both in the appsettings.json and in PKSM.
### 1.0.1 and later
This will no longer occur.

## My GPSS database is blank.
### 1.0.0
If you didn't follow [the guide](./Using-the-GPSS-Backup-Database), please do so and then come back here if it still doesn't work.

This could be caused by a few things, but the simplest explanation is likely that the gpss.db isn't in the directory that you're running the server from (see the section above about appsettings.json).

Make sure that it is named `gpss.db` and not something like `gpss.db.1` or `gpss.db (1)`
### 1.0.1 and later
The setup wizard will have prompted you if you didn't have a `gpss.db` the first time you ran a version newer than 1.0.0. If you chose not to download it at the time, you will need to follow the manual instructions on [the guide](./Using-the-GPSS-Backup-Database#manual-download)

## Server gives the error `GPSS Console Binary is missing from disk`
This occurs if the GpssConsole binary is unable to be found by Local GPSS. When you download version 2.0.0 or later, inside the zip file you will find the local-gpss binary and a bin folder containing the GpssConsole binary. The bin folder **must** be placed next to the local-gpss binary and it *must* contain the GpssConsole binary within it for GPSS to function properly.

Without it, you cannot run legality functions (legality check and auto legality) nor can you upload any Pokemon to GPSS.


## My error isn't listed here or this guide didn't help.
If you weren't able to resolve your issue, please join the [FlagBrew discord](https://discord.gg/bGKEyfY) and ask for assistance in the `#gpss-general` channel.
