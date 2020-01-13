# FAQ

* **Masscan does not run and starts nmap instead**
* nmap is automatically started when Masscan crashes. Make sure the interface and IP are set correctly.

* **Spitzer randomly crashes**
* Well, this can have a lot of causes. First, check if all the used tools are on the same version as they are developed for. You can find that [here](https://github.com/Riqky/Spitzer/wiki/tools). If that does not resolve it, please check the exsitsing issues, including the closed one's. Lastly you can open an issue, if you do so, make sure you think about the following topics: In which tool or stage does the command occour? What options did you set? Can you reproduce the issue? Also, make sure to keep all the files in the working directory of spitzer, especially the `debug` folder.