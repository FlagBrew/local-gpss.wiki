## I launched the application but a black window popped up and then disappeared
This means that the program ran into a problem and didn't successfully start, to be able to grab the error log, please make sure to run the program within a terminal/command prompt window, this allows us to assist you should you be unable to resolve your issue through the troubleshooting page.

## I updated my appsettings.json but now the server won't start

Make sure that your JSON isn't malformed, use https://jsonlint.com/ to validate the JSON, and correct any issues within it.

## My JSON is valid, but it complains about the port being in use.
This means that the port you chose to select, is already in use, and you should choose another one.

## I get permission denied with my port
Ports from 1-1024 are restricted ports on Unix systems (Linux and Mac), and will likely need to be run using the root account, this is **STRONGLY** not recommended, and you should just select a higher port (you probably tried to use port 80 but that's a restricted port).

I'm not certain if this occurs on Windows as well, but just to be on the safe side, always use a higher port than the first 1024.

## I changed my appsettings.json but it's still using `localhost:5000`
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

## It's listening on 0.0.0.0:<PORT> but PKSM still can't communicate with it
There's a possibility your firewall may be blocking the port, please use Google and look for how to add an allow rule to the firewall based on what your operating system is.

It's also possible you may have entered the wrong IP into PKSM, please verify it before trying to mess with your firewall.

## I get some weird error about https
When you're configuring the URLs, make sure you use `HTTP` and not `HTTPS`. This means both in the appsettings.json and in PKSM.

## My GPSS database is blank.
If you didn't follow [the guide](./Using-the-GPSS-Backup-Database), please do so and then come back here if it still doesn't work.

This could be caused by a few things, but the simplest explanation is likely that the gpss.db isn't in the directory that you're running the server from (see the section above about appsettings.json).

Make sure that it is named `gpss.db` and not something like `gpss.db.1` or `gpss.db (1)`

## My error isn't listed here or this guide didn't help.
If you weren't able to resolve your issue, please join the [FlagBrew discord](https://discord.gg/bGKEyfY) and ask for assistance in the `#gpss-general` channel.
