## Installing

- At present readyGo does not support any package manager for Mac and Windows, yet there are few ways to do that.

- Any versions other than 64 bit of Linux,Windows and Mac , should be compiled from the source.

- readyGo binaries are given as .deb,.rpm and .apk package formats for different Linux OS types.

#### - For deb/rpm/apk:

- Download the .deb or .rpm or .apk from the [releases page](https://github.com/JitenPalaparthi/readyGo/releases/) . To install follow the below steps respectively
- [watch this video](https://youtu.be/-UBEC7Au5v8)
- To use .deb package like in Ubuntu

   ``` 
   dpkg -i readyGo_vX.X.X_amd64.deb
   
   # To Verify
   
   readyGo version 

   # it returns readyGo  vX.X.X

   # vX.X.X means the version you download.

   ```
- To use .rpm package like in centOS

   ``` 
   rpm -i readyGo_vX.X.X_amd64.rpm
   
   # To Verify
   
   readyGo version 

   # it returns readyGo  vX.X.X

   # vX.X.X means the version you download.


   ```
- To use .apk package like in Alpine
   ```
   apk add --allow-untrusted readyGo_vX.X.X_amd64.apk
   
   # To Verify

   readyGo version 

   # it returns readyGo  vX.X.X

   # vX.X.X means the version you download.

   ```

- For Mac [download from releases page](https://github.com/JitenPalaparthi/readyGo/releases/) (respective versions)

   ```
   # make sure the version and OS and its type 

   sudo tar -xzvf readyGo_vX.X.X_Darwin_x86_64.tar.gz

   sudo mv readyGo /usr/local/bin

   # To Verify

   readyGo version 

   # Based on your settings at times Mac does not allow to install executables from third party vendors. If so, goto settings and make sure to enable readyGo binary to work

   # it returns readyGo  vX.X.X

   # vX.X.X means the version you download.

   ```
- For Windows  [download from releases page](https://github.com/JitenPalaparthi/readyGo/releases/) (respective versions)
 
   ``` 
   # Download windows compatible version

   # open PowerShell. Make sure tar is installed , latest version of Windows 10 usually comes with tar tool for PowerShell.

   tar -xzvf readyGo_vX.X.X_Windows_x86_64.tar.gz

   # Add it to path environment

   readyGo.exe version

   # it returns readyGo  vX.X.X
   ```
 
#### - Compiling from source

   If you just want to build from source for whatever reason, may be you want the binary for arm processor etc, follow these steps:

   #### Clone:

   ``` 
   git clone https://github.com/JitenPalaparthi/readyGo.git 

   cd readyGo
   ```

   #### Get the dependencies:

   ```
   go get ./...
   ```
   #### Build:

   ```
   go build -o readyGo .
   ```
   #### Verify it:

   ```
   ./readyGo --version
   ```
#### - How to download and install from command line ;Suitable for tooling

- The below curl and wget collectively gives proper url and then downloads. The below download only .deb latest version
 
 ``` curl -s https://api.github.com/repos/JitenPalaparthi/readyGo/releases/latest | grep "browser_download_url.*deb" | cut -d : -f 2,3 | tr -d \" | wget -qi -
 ```

 - If you know the version then , you can also download . The below downloads v0.1.3 of readyGo_0.1.3_Linux_x86_64.tar.gz version

``` wget https://github.com/JitenPalaparthi/readyGo/releases/download/v0.1.3/readyGo_0.1.3_Linux_x86_64.tar.gz
```

#### How to install and run; Terminal session

- [![Clock on How to Install and runc ](https://github.com/JitenPalaparthi/readyGo/blob/master/assets/ReadyGoBold-QuickStart.png)](http://showterm.io/7d589848ec11c36abba2e "readyGo terminal session")




