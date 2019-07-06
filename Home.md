# 安装方式
1. 在线安装：在idea插件仓库中搜索RedsoftYapiUpload即可找到该插件
2. 离线安装：clone该源码打包为jar包，打开idea preferneces->plugins-> install plugin from disk,导入该jar包
# 配置
在项目目录下，.idea 文件夹下，找到misc.xml (如果找不到.idea 请查看是否被折叠或被隐藏) 如果是 .ipr 模式创建的 就找到 项目名.ipr
```
<component name="yapi">
  <option name="projectToken">yapi 中项目token</option>
  <option name="projectId">yapi 中项目id</option>
  <option name="yapiUrl">http://127.0.0.1:3000</option>
</component>
```
【注】：
* token 获取方式：打开yapi ->打开项目->设置->token 配置
* 项目id 获取方式：打开yapi ->打开项目->设置->项目配置->项目ID
* yapiUrl 获取方式：部署的yapi 地址
# 文档生成规则
### 1:插件如何生成属性备注 ,通过获得字段备注中的注释
```
/** 
* 年龄
*/
private Integer age;
```

