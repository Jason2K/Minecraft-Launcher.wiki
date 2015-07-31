### 介紹 ###
Minecraft 1.6啟動器啟動模式與舊啟動器不盡相同，但它有更多的功能，這就是我在反向工程花了這麼長時間的原因。

### 啟動過程概述 ###
本部分簡要介紹了該怎麼做：

1. 檢查需要哪些Library（你應該已經下載了他們）。
2. 您需要您想玩的版本。
3. 您必須已經登錄並且有Session Token及UUID。
4. 在每次啟動前，您切記在某處提取Natives。您提取它們的目錄被稱為[PATH_TO_NATIVES]
5. 根據這個頁面的說明構建命令，並運行它。這將啟動遊戲。

### 讓我們構建在命令行... ###
Minecraft現在可以不使用Java編程知識進行啟動。這意味著你可以在任何你想要的編程語言構建啟動器！你需要做的唯一的事情就是建立非常長的命令並且運行它，所以讓我們進去。

我已經成功地捕捉到啟動Minecraft的命令（再次，敏感值被替換）。這個命令實際上是在我的Linux系統測試，所以，如果你手動提取Natives到`/home/username/.minecraft/versions/1.7.4/1.7.4-natives-465710590807496`您可以運行Minecraft透過以下命令：
```
/usr/lib/jvm/java-6-openjdk-amd64/jre/bin/java 
-Xmx1G 
-Djava.library.path=/home/username/.minecraft/versions/1.7.4/1.7.4-natives-465710590807496
-cp 
/home/username/.minecraft/libraries/java3d/vecmath/1.3.1/vecmath-1.3.1.jar:/home/username/.minecraft/libraries/net/sf/trove4j/trove4j/3.0.3/trove4j-3.0.3.jar:/home/username/.minecraft/libraries/com/ibm/icu/icu4j-core-mojang/51.2/icu4j-core-mojang-51.2.jar:/home/username/.minecraft/libraries/net/sf/jopt-simple/jopt-simple/4.5/jopt-simple-4.5.jar:/home/username/.minecraft/libraries/com/paulscode/codecjorbis/20101023/codecjorbis-20101023.jar:/home/username/.minecraft/libraries/com/paulscode/codecwav/20101023/codecwav-20101023.jar:/home/username/.minecraft/libraries/com/paulscode/libraryjavasound/20101123/libraryjavasound-20101123.jar:/home/username/.minecraft/libraries/com/paulscode/librarylwjglopenal/20100824/librarylwjglopenal-20100824.jar:/home/username/.minecraft/libraries/com/paulscode/soundsystem/20120107/soundsystem-20120107.jar:/home/username/.minecraft/libraries/io/netty/netty-all/4.0.10.Final/netty-all-4.0.10.Final.jar:/home/username/.minecraft/libraries/com/google/guava/guava/15.0/guava-15.0.jar:/home/username/.minecraft/libraries/org/apache/commons/commons-lang3/3.1/commons-lang3-3.1.jar:/home/username/.minecraft/libraries/commons-io/commons-io/2.4/commons-io-2.4.jar:/home/username/.minecraft/libraries/net/java/jinput/jinput/2.0.5/jinput-2.0.5.jar:/home/username/.minecraft/libraries/net/java/jutils/jutils/1.0.0/jutils-1.0.0.jar:/home/username/.minecraft/libraries/com/google/code/gson/gson/2.2.4/gson-2.2.4.jar:/home/username/.minecraft/libraries/com/mojang/authlib/1.2/authlib-1.2.jar:/home/username/.minecraft/libraries/org/apache/logging/log4j/log4j-api/2.0-beta9/log4j-api-2.0-beta9.jar:/home/username/.minecraft/libraries/org/apache/logging/log4j/log4j-core/2.0-beta9/log4j-core-2.0-beta9.jar:/home/username/.minecraft/libraries/org/lwjgl/lwjgl/lwjgl/2.9.1-nightly-20131120/lwjgl-2.9.1-nightly-20131120.jar:/home/username/.minecraft/libraries/org/lwjgl/lwjgl/lwjgl_util/2.9.1-nightly-20131120/lwjgl_util-2.9.1-nightly-20131120.jar:/home/username/.minecraft/libraries/tv/twitch/twitch/5.12/twitch-5.12.jar:/home/username/.minecraft/versions/1.7.4/1.7.4.jar
 net.minecraft.client.main.Main
--username USER
--version 1.7.4 
--gameDir /home/username/.minecraft 
--assetsDir /home/username/.minecraft/assets 
--assetIndex 1.7.3 
--uuid 123456789123456789123456789 
--accessToken 123456789123456789123456789
--userProperties {"twitch_access_token":["123456789123456789123456789"]} 
--userType mojang
```
### 理解命令 ###
從我的理解，這個命令的概括如下：
```
[PATH_TO_JAVA]/java 
[JAVA_PARAMETERS]
Djava.library.path=[PATH_TO_NATIVES]
-cp [PATH_TO_LIBRARY]:[PATH_TO_LIBRARY]:[PATH_TO_LIBRARY]:...
[MINECRAFT_MAIN_CLASS]
--username [USER]
--version [MC_VERSION]
--gameDir [GAME_DIRECTORY]
--assetsDir [ASSETS_DIRECTORY]
--assetsIndex [ASSETS_INDEX_NAME]
--uuid [PLAYER_UUID]
--accessToken [SESSION_ID]
--userProperties [USER_PROPERTIES]
--userType [USER_TYPE]
--server [SERVER_IP]
--port [SERVER_PORT]
```
注意：在Windows系統上，`[PATH_TO_LIBRARY]`字符串是`;`而不是`:`分隔，`:`是用於* nixes上。

### 命令的選項 ###
此表是不是最終版本，可以在任何時間更改（向右滾動才能看到示例值）：

|屬性名稱|命令行選項|意義|可接受值|範例|
|:-----------:|:----------|:-------------------|:--------------|:------|
|PATH_TO_JAVA|沒有|Java位於哪裡|文件路徑|/usr/lib/jvm/java-6-openjdk-amd64/jre/bin/java|
|JAVA_PARAMETERS|沒有|你想Java做什麼|任何的Java參數|-Xmx1G -Xms1G|
|PATH_TO_NATIVES|-Djava.library.path=|您提取的Natives（`.so`、`.dll`）|文件路徑|/home/username/.minecraft/versions/1.7.4/1.7.4-natives-465710590807496|
|PATH_TO_LIBRARY|檢查上述格式|任何Jar文件的位置|文件路徑|/home/username/.minecraft/libraries/java3d/vecmath/1.3.1/vecmath-1.3.1.jar|
|MINECRAFT_MAIN_CLASS|沒有|在`minecraft.jar`的Class，它包含的主要Method|Java類別名稱（在下載Jar接收）|net.minecraft.Minecraft|
|USER|--username|玩家名稱|字符串|Tomsik68|
|MC_VERSION|--version|我們將要玩的Minecraft的版本（*待辦事項：它被使用*？）|字符串|1.7.4|
|GAME_DIRECTORY|--gameDir|你的`.minecraft`文件夾|文件路徑|/home/username/.minecraft|
|ASSETS_DIRECTORY|--assetsDir|你的`assets`文件夾|文件路徑|/home/username/.minecraft/assets|
|ASSETS_INDEX_NAME|--assetsIndex|使用哪些`assets`索引（說明文件製作中）|字符串|1.7.3, legacy,...|
|PLAYER_UUID|--uuid|玩家的UUID|字符串|5df1asd65f1asd65fas1|
|SESSION_ID|--accessToken|Session ID（身份驗證的一部分）|字符串|as4df6845asdf6as|
|USER_PROPERTIES|--userProperties|通過Yggdrassil身份驗證接收的用戶屬性|JSON目標|`{"twitch_access_token":["123456789abcdefghijklmnopqrstuvwxyz123456789"]}`
|USER_TYPE|--userType|用戶帳戶的類型|`mojang`／`legacy`|mojang|
|SERVER_IP|--server|連接到伺服器的IP地址（可選）|IP地址|127.0.0.1|
|SERVER_PORT|--port|連接到伺服器的端口（僅在特定端口的伺服器）|端口號碼|25565|

### 下一步做什麼 ###
只要運行該命令。無論是在Java中使用`ProcessBuilder`，在Python中使用`subprocess`或在Visual Basic中使用`Shell`，它始終都能工作。
啟動的工作確實是在那裡結束。Minecraft會此步驟之後運行。提示：如果你想要一個整齊一點的控制台窗口，你需要做的是從進程的標準輸出數據流中讀取。但是，你需要查找你的編程語言教程要做到這一點，因為我只知道如何在Java中做到這一點（`Process.getInputStream()`也許可以使用，像我在TestMCDownloadLaunch連同一個`BufferedReader`逐行讀取輸入）。
