
### TODO

#### 1. 跑通一个地图
原则：  真实 GeoJSON → 提取骨架 → LLM 筛选 + 重命名 → 人工补充室内     

    1.1 寻找一个现实中的cozy 小镇
    目前已经缩小到缅因州**Millinocket, Maine**
    因为1.相对封闭 2.人口合适（4000人左右，理想态是2000-3000人） 3. 有丰富历史和背景故事，还有服务当地的报纸magic city morning star（填充很多历史细节）4. 可以借助飞机、造纸、户外来创造话题。https://web.archive.org/web/20110603030448/http://www.magic-city-news.com/ https://en.wikipedia.org/wiki/Millinocket,_Maine
    https://overpass-turbo.eu
    1.2 其实这个小镇不想第一次用，因为有很多非典型的cozy元素，所以还打算选择一个更典型更老套的地图原型。
    1.3 后续流程都没跑通，感觉有很多坑，但是未知。
    1.4 一些其他制图工具： 中世纪主题： https://watabou.itch.io/medieval-fantasy-city-generator ProbableTrain's City Generator
    1.5 调研一下其他小说中的典型小镇 St. Mary Mead

graph TD
    A[🌍 OpenStreetMap GeoJSON] --> B(🧹 Python清洗脚本)
    B --> |"去除噪音，坐标归一化"| C[🦴 干净的骨架数据]
    
    C --> D{🤖 LLM 风格化器}
    D --> |"把星巴克改成贝蒂派店"| E[🎨 风格化骨架]
    
    E --> F{📐 几何切分算法}
    F --> |"大楼切小房"| G[🏠 带有房间的建筑]
    
    G --> H{🎭 戏剧性注入器}
    H --> |"强行插入警察局"| I[📍 关键地标]
    H --> |"建立秘密视线/通道"| J[🔗 叙事连接]
    
    I & J --> K[📜 最终 Atlas JSON]


#### 地图可视化



#### 地图测试机器人



#### 上传github


#### 思考更多未来形态