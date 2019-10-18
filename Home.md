### 使用方法
使用build文件夹中的three.webapp.js 或者three.webapp.min.js 
```
import * as THREE from './libs/three.weapp.min.js'

Page({
  data: {},
  onLoad: function () {
    wx.createSelectorQuery()
      .select('#gl')
      .node()
      .exec((res) => {
        const canvas = new THREE.Canvas(res[0].node)
        //编写THREE代码
      })
  },
})


```

