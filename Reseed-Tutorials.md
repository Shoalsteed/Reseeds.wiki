
# File Based Reseed Hosts
Most new I2P routers join the network by bootstrapping with the help of a reseed service. However, reseed services are centralized and comparatively easy to block, considering the emphasis on de-centralized and un-blockable connections in the rest of the I2P network. If a new I2P router finds itself unable to bootstrap, it may be a possible to use an existing I2P router to generate a working “Reseed bundle” and bootstrap without the need of a reseed service.

It is possible for a user with a working I2P connection to help a blocked router join the network by generating a reseed file and passing it to them via a secret or non-blocked channel. In fact, in many circumstances, an I2P router that is already connected will not be affected by reseed blocking at all, so having working I2P routers around means that existing I2P routers can help new I2P routers by providing them with a hidden way of bootstrapping.

**Generating a Reseed Bundle**
To create a reseed bundle for others to use, start by going to the Configuration section of your router console. This can be found at http://127.0.0.1:7657/console in the sidebar. Click on "Configuration. On the configuration page you will find an option in the top menu called Reseeding. On the reseed configuration page, choose the **Reseed From File** option.

Click the button the button to create a Reseed Zip.

A zip file will be generated containing enough information to bootstrap a new I2P router. Download the file. This file can be used to bootstrap a new, un-bootstrapped I2P router.

**How to Reseed From a File**

Obtain an i2preseed.zip file from a friend who has an I2P router running, or from another trusted source. Go to the configuration section of your router console. This can be found at http://127.0.0.1:7657/console in the sidebar. Click on "Configuration. On the configuration page you will find an option in the top menu called Reseeding.

Click the button that says “Select zip or su3 file” and select the reseed file. 

Next, choose "reseed from file."

You are done! Your router will use the file to bootstrap and join the I2P network.
