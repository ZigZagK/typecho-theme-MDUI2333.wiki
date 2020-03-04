Meting插件不会解析文章之外的短代码，所以需要参考MetingJS的格式自己写，这里有三个坑。

1. MetingJS版本

   Meting插件中MetingJS的版本是低版本，格式与最新的不符，应该使用[低版本的格式](https://github.com/metowolf/MetingJS/tree/3ded12563fe1fd0744d762da3103abac585e5ec7)。

2. 接口保护

   **注：MDUI2333(版本`>=1.4.0`)已经对Meting插件进行了适配，无需手动添加`data-auth`！**

   Meting插件内置了API，但是内置的API有接口保护，导致全站APlayer无法解析。

   解决方法有两种：

   1. 使用METO的API`https://api.i-meto.com/meting/api?server=:server&type=:type&id=:id&r=:r`或其他没有接口保护的API。
   2. 在参数中加上`data-auth=XXX`，`XXX`的生成规则为`md5(salt + data-server + data-type + data-id + salt)`。其中`salt`表示Meting插件设置中接口保护的字符串，`data-server,data-type,data-id`即APlayer代码中的参数，`md5()`表示`md5`(32位小写)加密。

      举个例子，如果`salt`为`ZigZagK`：
      ```html
      <div class="aplayer"
          data-server="netease"
          data-type="playlist"
          data-id="689819588"
          data-auth="XXX">
      </div>
      ```
      那么`XXX`就是`md5(ZigZagKneteaseplaylist689819588ZigZagK)`，即`b5aebdabc4b5d3720d47f5fd1077445a`。

   第一种比较方便，第二种比较麻烦但是可以使用自己的API以及缓存功能。

3. 切换页面时停止播放

   **注：请使用配套版的[Meting](https://github.com/ZigZagK/APlayer-Typecho)插件，已经进行了替换。**

   需要替换插件中的`Meting.min.js`，参考[这里](https://github.com/MoePlayer/APlayer-Typecho/pull/60)。