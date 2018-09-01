This wiki is for the SAMD21 xplained pro and Microchips ATAES132a Crypto EEPROM. I created the ATAES132 library and Example project to be easy to use and understand.

![Menu](https://i.imgur.com/RPGU3gD.png)

## Project Setup in AS7 (in work)

For this Project, you will need to be familiar with Atmel's (MicroChips) Atmel Studio 7 and ASF. 

1. Create a new Project in AS7 for the SAMD21 xplained pro
2. Add the following Modules:

![Require Modules](https://i.imgur.com/OPyXC3v.png)

3. Create the a folder called 'usart' under the src folder
4. Right click on the new 'usart' folder and click add existing item. Navigate to the sercom_usart folder and add the 2 files: 

sercom_usart_config.h
sercom_usart_config.c

5. Next you need to add the libtomcrypt folder and ataes132a folder to your project. The easiest way to do this is to copy the libtomcrypt folder and  and ataes132a folder and paste them directly in the src folder. Next, in the solution explore, right click on the libtomcrypt folder and select Include in Project. Do the same for the ATAES132a folder

6. Under the projects properties, add the following directories

![Directories](https://i.imgur.com/1ys7X87.png)

7. In the examples folder, navigate to ataes132a and copy the remaining files to your source file. 

8. You project structure should look like this:

![Structure](https://i.imgur.com/0NNTTXP.png)

9. The last step is to remove files from the libtomcrypt lib. 

10. Expand the libtomcrypt/src/ciphers folder

11. Remove the highlighted files by selecting them and click delete, then remove (do not pertinently delete them!)

![libtomcrypt folder](https://i.imgur.com/itDpiZ5.png)

12. Remove the following files (do not pertinently delete them!)
![](https://imgur.com/mYIY1UC.png)
13. Remove the following file (do not pertinently delete it!
[Delete the aes_tab.c](https://imgur.com/mYIY1UC.png)!)
14. Remove the following files (do not pertinently delete them!)
![](https://imgur.com/koBObEP.png)
15. Remove the following files (do not pertinently delete them!)
![](https://imgur.com/L3foARK.png)
16. Add the libtomcrypt directories to the Toolchiain
![](https://imgur.com/z9w7xjv.png)
17. Test it.

    #include <asf.h>
    #include "tomcrypt.h"
    int ret = 0;
    int main (void)
    {
      system_init();
      ret = register_cipher(&aes_desc);
    
      if (ret != 0){
        // handle her
      }
    }
