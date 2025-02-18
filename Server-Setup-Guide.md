To get started with Local GPSS, head to the [latest release](https://github.com/FlagBrew/local-gpss/releases/latest), and grab the zip file pertaining to your operating system:

- Windows: win64.zip
- Linux: linux64.zip 
- Mac Intel: osx-x64.zip  
- Mac M1: ~~osx-arm64.zip~~ (use the osx-x64.zip)

> [!WARNING]
> Given these binaries are not signed, you may have an issue running this on a Mac, any executable that was not compiled on the Mac itself and that is not signed, will not be allowed to execute when downloaded from the internet, this is a security feature. To get around this you can clear the attributes on the executable that has it marked as downloaded from the internet. 
>
> To accomplish this, you can run `xattr -c local-gpss && xattr -c *.dll && xattr -c *.dylib` inside the directory where the local-gpss binary is located. Keep in mind that this is bypassing a security feature, so don't do this for random applications you get off the internet or ones you don't trust.
>
> Alternatively, you could always pull down the source code and compile it yourself, that way you can be certain that what you're running is 100% safe. 
>
> Also the ARM64 build would not work, because it isn't signed so Apple's Security Daemon thing, kept killing the arm64 build, but the x64 build ran fine, thanks Apple >_<

Once you have it downloaded to the machine you intend to run it on, go ahead and extract the zip file, you should now have a folder that matches the name of the zip file you had downloaded (so for win64.zip, the folder would be called win64).

---

Once extracted, head into the newly created folder, and look for a file called `appsettings.json`, you'll want to open this file up in a text editor (notepad) or a code editor (vscode for instance), the contents of the file should look something like this.

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

by default, the application is going to listen on `localhost:5000`, which means PKSM won't be able to communicate with the server, to get around this, there are two options, option one is to run the application with a flag `--urls=http://0.0.0.0:<PORT HERE>/` (for instance, if you wanted to listen on port 8080, it would be `--urls=http://0.0.0.0:8080/`), option one is fine if you're comfortable with the command line/terminal, but for those who aren't, option two is going to be the best option for them.

Option two, is to modify the appsettings.json, and add a new configuration option after `AllowedHosts`, the configuration option in question is this:

```json
  "Kestrel": {
    "Endpoints": {
      "Http": {
        "Url": "http://0.0.0.0:<PORT HERE>"
      }
    }
  }
```

(replace `<PORT HERE>` the port you want)

So, if you wanted it to listen on `0.0.0.0:8080` (which means it'll listen on all addresses assigned to your machine), your appsettings.json file would be modified to look like this:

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

Once you save the file, you should be good to go.
>[!NOTE]
> The working directory you are running the executable from, must contain the appsetting.json for this to work, otherwise it will default back to `localhost:5000`
>
> If you drag the executable into the terminal/command prompt to get the absolute path, but the terminal's current directory is different from that path, then it will not use appsettings.json

---

For Windows, you can just double click on `local-gpss.exe` and it should run just fine, it'll open up a terminal with some output to indicate it is listening on the port you specified.

>[!NOTE]
> When you start the server for the first time on Windows, you'll likely get a firewall prompt asking you if you want to allow the application on the firewall, please click yes otherwise the firewall will block the application and PKSM won't be able to communicate with it.

For Linux/Mac, you may need to mark the `local-gpss` binary as executable, you can use the terminal for this and run the command `chmod +x local-gpss`, or in some cases, you may be able to right click on the binary, click on properties, and mark it as executable from there.

Additionally, it may not automatically open a terminal on Linux/Mac, so if you wanted to stop the server, you'd need to use something like `htop` to kill the process, to avoid having to do that, I recommend just launching the binary from the terminal.

Assuming you did everything right, you should see some lines in the window that look like this:

```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://0.0.0.0:<YOUR PORT>
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Production
```

If you do, then you're almost good to move onto configuring PKSM to use Local GPSS.

If you don't, then you'll want to review the [troubleshooting page](./Server-Troubleshooting)

---

Before you can move onto PKSM, you'll need to make note of your server's IP.

On windows, you can use the `ipconfig` command in command prompt, you'll want to find the `IPV4 Address` of the network adapter your computer is using (typically this'll start with `192.168`).

On Linux/Mac, you can use `ip addr` or `ifconfig` and you'll be looking for `inet <ip here>/<notation here>` (for most home users, this would probably be `inet 192.168.x.x/24` replace `x.x` with the value you see)

Make note of this IP address and now you can move onto configuring PKSM.