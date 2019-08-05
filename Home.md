Welcome to the smooth-upload-view wiki!
## 接入
### 1.在build.gradle文件中加入：implementation 'com.github.ssywbj:smooth-upload-view:v1.0'
### 2.在styles.xml文件的“AppTheme”style中加入suvProgressColor及suvCornersRadius属性并赋值
#### `<item name="suvProgressColor">#88000000</item><!--定义SmoothUploadView遮罩层（ProgressBar）背景（必须）-->`
#### `<item name="suvCornersRadius">6dp</item><!--定义SmoothUploadView为圆角，默认为直角（非必须）-->`
### 3.详细的API使用方法请参加Demo