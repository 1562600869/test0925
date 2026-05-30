## 1. 架构设计

```mermaid
flowchart TB
    subgraph "前端层"
        "index.html" --> "CSS样式"
        "index.html" --> "Canvas画布渲染"
        "index.html" --> "交互事件处理"
        "index.html" --> "数据管理模块"
    end
    subgraph "数据层"
        "数据管理模块" --> "localStorage"
    end
```

纯前端单文件架构，所有 HTML/CSS/JS 均内联于 index.html，无外部依赖。

## 2. 技术说明
- 前端：纯原生 HTML5 + CSS3 + JavaScript（ES6+）
- 构建工具：无，直接打开 index.html 运行
- 后端：无
- 数据库：localStorage（浏览器本地存储）
- 外部库：无

## 3. 路由定义
| 路由 | 用途 |
|------|------|
| index.html | 单页应用，包含所有功能 |

## 4. API 定义
无后端 API，所有数据操作在客户端完成。

## 5. 数据模型

### 5.1 数据模型定义

```mermaid
erDiagram
    TankLayout ||--o{ Plant : contains
    TankLayout ||--o{ SubstrateZone : contains
    TankLayout {
        number tankWidth
        number tankHeight
        string id
        number updatedAt
    }
    Plant {
        string id
        string name
        string color
        number x
        number y
        number radiusX
        number radiusY
        string type
    }
    SubstrateZone {
        string id
        string name
        string color
        number x
        number y
        number width
        number height
    }
```

### 5.2 数据定义语言（localStorage JSON 结构）

```json
{
  "tankLayout": {
    "id": "uuid",
    "tankWidth": 60,
    "tankHeight": 30,
    "updatedAt": 1717000000000,
    "plants": [
      {
        "id": "uuid",
        "name": "迷你矮珍珠",
        "color": "#2d8a4e",
        "x": 100,
        "y": 80,
        "radiusX": 12,
        "radiusY": 10,
        "type": "ellipse"
      }
    ],
    "substrateZones": [
      {
        "id": "uuid",
        "name": "白色砂区",
        "color": "#f5e6c8",
        "x": 0,
        "y": 0,
        "width": 200,
        "height": 100
      }
    ]
  }
}
```

## 6. 核心交互逻辑

### 6.1 画布渲染流程
1. 根据鱼缸尺寸计算缩放比例，适配画布显示区域
2. 绘制浅色网格背景（每5cm一条线）
3. 按顺序绘制：底沙分区 → 水草图标 → 选中高亮
4. 水草使用 fillStyle 绘制椭圆 + 描边，选中时显示虚线边框

### 6.2 拖拽交互
1. mousedown 检测点击目标（水草/底沙分区）
2. mousemove 计算偏移量，更新坐标并重绘
3. mouseup 结束拖拽，保存到 localStorage

### 6.3 导出 PNG
1. 创建临时 Canvas，去掉选中高亮等UI元素
2. 绘制纯净布局图
3. canvas.toDataURL('image/png') 生成下载链接
