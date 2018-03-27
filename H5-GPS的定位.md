# H5 GPS定位基本语法
  1. navigator.geolocation有几个方法。首先获取经纬度的方法为
  2. navigaotr.geolocation.getCurrentPosition(successFn,errorFn）
  3. 使用定位的语法必须是HTTPS的页面。HTTP的地址不可用。
  4. 使用定位的语句时会提醒用户是否允许，如果用户不允许，那么将无法使用
  5. 使用获取位置的语法将获得经纬度。如果需要将其转成城市，使用第三方API，如腾讯、百度地图API。将经纬度给他让其转换。
  ps： 关乎HTTPS的小知识。如果该网址为HTTPS，那么他加载的所有网络资源都必须是https的。列入第三方地图API。

