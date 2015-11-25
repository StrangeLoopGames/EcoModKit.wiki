First of all, we have to install:

* **Unity 5**
* **Visual Studio 2015 Community Edition**.
* **WebEssentials** https://visualstudiogallery.msdn.microsoft.com/ee6e6d8c-c837-41fb-886a-6b50ae2d06a2

Then enter in the **GitHub** repository and click “**Download Zip**”, you can use **GitHub** client or **SourceTree** for example but in this tutorial we are going to make it manually.

**GitHub Repository:**
https://github.com/StrangeLoopGames/Eco

![](http://i62.tinypic.com/9aaes9.png)

At this point you should have downloaded “Eco-master.zip”, uncompres it.

**SVN Repository – Art Assets**
https://svn.strangeloopgames.com/ecoart

For the SVN repository we are going to use **TortoiseSVN**, then install it (You need restart the computer once installed because is a Windows Shell Extension)
http://tortoisesvn.tigris.org     

Now, you have to click in the folder where you want to create the SVN repository 
![1_Eco_Tutorial.png](http://i61.tinypic.com/53cxl.png)

Press SVN_Checkout

![2_Eco_Tutorial.png](http://i58.tinypic.com/29ndx1e.png)

Write the URL of repository:
https://svn.strangeloopgames.com/ecoart  

When you press ok, you are going to be ask by an User/Password (ecodev/devtier)

![3_Eco_Tutorial.png](http://i58.tinypic.com/200dzbn.png)

Then the download starts.

Now, we have to relocate the files in this way:

![6_Eco_Tutorial.png](http://i57.tinypic.com/qrnjgg.png)

**We have our files in this way:**

![5_Eco_Tutorial.png](http://i57.tinypic.com/33kqiyx.png)

For achive this, we have to create a folder “Content” and place Art, WebBin and CreateSymlinks.bat, and then place Content folder into Eco-master folder.

![7_Eco_Tutorial.png](http://i59.tinypic.com/l9npx.png)
![8_Eco_Tutorial.png](http://i62.tinypic.com/2e15el0.png)
![9_Eco_Tutorial.png](http://i61.tinypic.com/28srgrc.png)

Now move into Content and **execute “CreateSymLinks.bat”**

This must appear:
![10_Eco_Tutorial.png](http://i60.tinypic.com/fdc3za.png) 

Now, navigate to Eco-master\Server and open **Server.sln**.

![11_Eco_Tutorial.png](http://i62.tinypic.com/2r2lmbr.png) 

Uncheck this.

![12_Eco_Tutorial.png](http://i57.tinypic.com/2zdy4ug.png) 

**RebuildSolution**

![13_Eco_Tutorial.png](http://i60.tinypic.com/2agtegi.png) 

Press **start ** for execute the server and test if all run ok, **you must see the server console and the Server Eco windows form interface**.

Close all, before use with the client you need to nav to **Eco-master\Server\Eco.Webserver** and **execute **with administration rights this .bat **AllowServerbindings.bat **for get ready the ports. 

**Ok, until here you have the server running without any problem. ^^**

Now we have to get ready the client in Unity.

**Open the Unity client:**
![14_Eco_Tutorial.png](http://i58.tinypic.com/33coq2v.png) 
![15_Eco_Tutorial.png](http://i62.tinypic.com/28qq8ec.png) 

How you can see, there is an error, we have to rename **Eco.Shared to Eco.Shared.dll** (At this point I don't know 100% if this is the best way to resolve this problem)

![16_Eco_Tutorial.png](http://i57.tinypic.com/347e0w1.png) 

![17_Eco_Tutorial.png](http://i57.tinypic.com/28s7les.png) 

**Now you can run the server and the client!**

**I hope this tutorial has been helpful.**