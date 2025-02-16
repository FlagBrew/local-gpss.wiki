> [!IMPORTANT]  
> You must at-least PKSM 10.1.2 installed (PKSM 10.1.3 or higher **STRONGLY** recommended) for this guide to work for you.
>
> You can see the version of PKSM you are running on the settings page,look at the top of the top screen: 
>
> ![1913-02-02_05-14-05 710_top](https://github.com/user-attachments/assets/46f992f4-e1cf-474b-bcf8-9b638f0ab03e)

Open the settings page on PKSM, and look for the API tab button

![1913-02-02_05-14-05 710_bot](https://github.com/user-attachments/assets/e112908d-8380-4555-a5bc-cf90be1ceeea)

When you click it, it'll take you to the API settings page.

![1913-02-02_05-14-10 353_bot](https://github.com/user-attachments/assets/75d2ba5a-454c-471f-8261-c1391ee18d96)

Click on the button for editing the server URL, it'll bring up a keyboard for you to enter the URL.

![1913-02-02_05-14-19 528_bot](https://github.com/user-attachments/assets/e3fd432b-fd1b-402a-84d7-cc806659910a)


> [!IMPORTANT]  
> Please pay attention to the hint text, the URL you enter **MUST** end with a `/` otherwise this will not work.

Now enter the `http://<IP>:<PORT>/` as the value (the IP is the address of your machine running local GPSS, and the port is the you configured, if you had followed the [previous steps](./Server-Setup-Guide) you should have the info you need).

For example purposes, this what it might look like when you have it filled out:

![1913-02-02_05-14-54 514_bot](https://github.com/user-attachments/assets/1562b005-22db-44ab-bd4f-d97836d7680d)

Click `OK` and you should be good to go.

To test this, head over to the storage page on PKSM, and click the Cloud Button, if it brings up cloud boxes, congratulations you have Local GPSS set up and are ready to go! (The boxes may be empty if you didn't use the gpss.db from the release, see [this guide](./Using-the-GPSS-Backup-Database) for how to use it)

![1913-02-02_05-16-38 957_top](https://github.com/user-attachments/assets/0c20fb2a-5b6c-404f-8225-47372864e262)

If you get an error, please check the [troubleshooting page](./PKSM-Troubleshooting) and if after that you still are unable to get it working, please join the [FlagBrew server](https://discord.gg/bGKEyfY) and ask for assistance in the `#gpss-general` channel.
