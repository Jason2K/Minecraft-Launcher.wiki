> 我想你應該先訪問的頁面，以找出我下面說的東西： [CLICK HERE TO VISIT IT](http://assets.minecraft.net/)

### 認識該XML ###
我會節錄頁面的一小部分：
```
<ListBucketResult>
<Name>assets.minecraft.net</Name>
<Prefix/><Marker/><MaxKeys>1000</MaxKeys><IsTruncated>false</IsTruncated>
<Contents>
<Key>11w47a/</Key>
<LastModified>2011-11-24T13:17:43.000Z</LastModified>
<ETag>"d41d8cd98f00b204e9800998ecf8427e"</ETag>
<Size>0</Size>
<Owner>
<ID>716859f044bea9edd8ae4f8bd8f3ddc2563f65128e03d6217b69c44c849a446e</ID><DisplayName>jensbergensten</DisplayName>
</Owner>
<StorageClass>STANDARD</StorageClass>
</Contents>
```
好吧，讓我們循序漸進地看看它的一些地方：
************************************************
```
<ListBucketResult>
<Name>assets.minecraft.net</Name>
<Prefix/><Marker/><MaxKeys>1000</MaxKeys><IsTruncated>false</IsTruncated>
```
我們不必理會這部分。這只是一些關於整個XML文件的信息。這裡沒有什麼是有用的。
<br />
```
<Contents>
<Key>11w47a/</Key>
<LastModified>2011-11-24T13:17:43.000Z</LastModified>
<ETag>"d41d8cd98f00b204e9800998ecf8427e"</ETag>
<Size>0</Size>
<Owner>
<ID>716859f044bea9edd8ae4f8bd8f3ddc2563f65128e03d6217b69c44c849a446e</ID><DisplayName>jensbergensten</DisplayName>
</Owner>
<StorageClass>STANDARD</StorageClass>
</Contents>
```
這是最有趣的部分。你會發現頁面上大量和這個一樣的東西。我要更深層次的解釋這個東西：
> ```
> <Key>11w47a/</Key>
> ```
> 這是Minecraft的版本。
> <br />
> ```
> <LastModified>2011-11-24T13:17:43.000Z</LastModified>
> ```
> 這是該版本的發布日期。
> <br />
> ```
> <ETag>"d41d8cd98f00b204e9800998ecf8427e"</ETag>
> ```
> 該文件的MD5校驗。
> <br />
> ```
> <Size>0</Size>
> ```
> 文件的大小。這實際上是一個目錄，所以它沒有大小。
> <br />
> ```
> <Owner>
> <ID>716859f044bea9edd8ae4f8bd8f3ddc2563f65128e03d6217b69c44c849a446e</ID><DisplayName>jensbergensten</DisplayName>
> </Owner>
> <StorageClass>STANDARD</StorageClass>
> ```
> 這是關於上載該文件的人以及存儲類別信息。我不知道什麼是存儲類別，但我們不必為此擔心太多。

### 構建版本列表 ###
我的方法是在亂七八糟的XML文件用它來找到Minecraft版本，我檢查了包含```minecraft.jar```的數值節點。這樣一來，你是永遠不會錯的。
```
<Contents><Key>11w47a/minecraft.jar</Key><LastModified>2011-11-24T13:20:06.000Z</LastModified><ETag>"2ad75c809570663ec561ca707983a45b"</ETag><Size>2242242</Size><Owner><ID>716859f044bea9edd8ae4f8bd8f3ddc2563f65128e03d6217b69c44c849a446e</ID><DisplayName>jensbergensten</DisplayName></Owner><StorageClass>STANDARD</StorageClass></Contents>
```
### 下載Jar！ ###
最後，我們分析了XML文件，現在可以下載Jar。假設我們發現了一個版本，這個數值：```11w47a/minecraft.jar```. 如果我們想下載它，我們所要做的就是用它的前綴```http://assets.minecraft.net/```。因此，下載Jar所使用的最終URL是：```http://assets.minecraft.net/11w47a/minecraft.jar```。你可以嘗試一下，它確實可以使用：
[http://assets.minecraft.net/11w47a/minecraft.jar](http://assets.minecraft.net/11w47a/minecraft.jar)。

### 下載LWJGL ###
這些版本的Minecraft需要你下載和解壓LWJGL 2.9.0（[http://sourceforge.net/projects/java-game-lib/files/Official Releases/LWJGL 2.9.0/lwjgl-docs-2.9.0.zip/download](http://sourceforge.net/projects/java-game-lib/files/Official%20Releases/LWJGL%202.9.0/lwjgl-docs-2.9.0.zip/download)）。需要這些Jar文件：`lwjgl.jar`、`lwjgl_util.jar`、`jinput.jar`以及各自平台的Natives文件。