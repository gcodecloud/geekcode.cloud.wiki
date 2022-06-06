### 0. 工作空间

“工作空间” 基本的开放环境管理，控制开发环境的资源和环境所用的操作系统

<img width="800" alt="image" src="https://user-images.githubusercontent.com/1196420/172104746-8d0ba65e-b16b-4b98-a666-b31ba982b5eb.png">

### 1. 切换工作空间

下来列表展示全部“工作空间”，点击选择，下面工作空间相应切换

### 2. 新建工作空间

创建新的工作空间，选择初始化的工作空间资源和对应工作环境

<img width="800" alt="image" src="https://user-images.githubusercontent.com/1196420/172105685-0f2918b6-4f38-4254-88be-fb678cea33ca.png">


### 3. 工作空间信息

<img width="800" alt="image" src="https://user-images.githubusercontent.com/1196420/172105548-aba3121b-01b7-4307-ad6e-b3dc1e8750e9.png">

* 工作工具名字
* 运行状态：运行中，启动中，已停止
* 操作系统镜像和版本
* 开发环境名称
* 创建人名称
* 创建时间
* 编辑区域
  * 编辑工作空间
  * 重启
  * 关闭
  * 删除

### 4. 应用列表

工作空间中可以操作的应用，目前已经支持的应用有：
* GeekCode IDE (兼容VSCode）
* Android Studio
* PyCharm
* WebStorm
* IntelliJ
* GoLand

### 5. 构建日志

构建“工作空间”时，后端同步日志

### 6. Dev URL
<img width="300" alt="image" src="https://user-images.githubusercontent.com/1196420/172106814-cd621fe1-03a0-43e5-adb0-17d5bf84cd55.png">

虚拟开发URL，用来映射工作空间空间端口，方便从外部访问。

相关文档：
* [How to use Dev URL](How-to-use-Dev-URL)

### 7. 资源使用
<img width="300" alt="image" src="https://user-images.githubusercontent.com/1196420/172107520-b2fd42b8-863b-4eb8-9e9c-73bc32b21f55.png">

显示工作空间目前使用CPU，内存和磁盘资源的情况。鼠标放上后，显示实时数据。