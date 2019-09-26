## 常见问题及解答
#### Q:功能不符合预期    
A:检查是否使用的是github上的最新版本
    
#### Q:图表能画出来，但下面表格是空的这个我该怎么排查    
A:只有触发报警后 && 启动了alarm组件 下面列表才会有数据    
   
#### Q:高级选择中，关键字具体指什么   
A:如果填写了关键字为 aaa，检测的页面中包含aaa则表示正常，不包含aaa就会报错   

#### Q:告警历史默认显示多久的数据
A: 默认展示30分钟的数据，时间可以在web配置文件中修改

#### Q:agent 报 no found
A: 很可能是agent和web组件的配置文件中 hostname 填写的不一致

#### Q:urlooker默认多少秒发一次请求
A: 60s一次，在配置文件中可以修改

#### Q:web的sql建表语句文件在哪里获取
A: https://github.com/710leo/urlooker/blob/master/sql/schema.sql

#### Q:strconv.ParseInt: parsing "user": invalid syntax 创建团队报这个错
A: 这个是前端兼容问题，暂时不好解决，换个浏览器即可

