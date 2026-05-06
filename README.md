# JK高级摄像机系统 - 全中文版

**作者:** JK Team  
**版本:** 1.0.0
Sorry, my debug mode is not turned off.

## 功能特点

- ✅ 左上角中文面板
- ✅ 底部中文操作提示
- ✅ F10中文菜单
- ✅ 3D中文标记
- ✅ 服务器ID显示
- ✅ 彻底冻结玩家
- ✅ 车辆禁用方向盘
- ✅ 碰撞检测

## 安装

1. 将 `JK_advancedcam` 放入 `resources` 目录
2. 在 `server.cfg` 添加：`ensure JK_advancedcam`
3. 重启服务器

## 操作说明

| 按键 | 功能 |
|------|------|
| `F7` | 切换摄像机模式 |
| `WASD` | 前后左右移动 |
| `Q/E` | 下降/上升 |
| `鼠标` | 控制视角 |
| `滚轮` | 缩放视野 |
| `R` | 重置摄像机 |
| `F10` | 打开设置菜单 |
| `ESC/退格` | 退出摄像机 |

## HUD布局

### 左上角中文面板
```
┌─────────────────┐
│ 自由摄像机 ID:1 │
├─────────────────┤
│ 位置   100,200  │
│ 视野   60°      │
│ 防碰撞 开启     │
│ 速度   0.5      │
└─────────────────┘
```

### 正中间下方中文
```
WASD移动 | 鼠标控制 | 滚轮缩放 | F10菜单 | ESC退出
```

### F10中文菜单
```
┌──────────────────────┐
│     摄像机设置       │
├──────────────────────┤
│ > 移动速度     0.5   │
│   旋转速度     1.0   │
│   缩放速度     1     │
│   最大距离     50米  │
│   防碰撞       开启  │
├──────────────────────┤
│ [快捷键]             │
│ 上下箭头: 选择       │
│ 左右箭头: 调整       │
│ 回车: 切换           │
│ F10/ESC: 退出        │
└──────────────────────┘
```

## 命令

- `/jkcam` - 切换摄像机
- `/jkreset` - 重置摄像机

## 导出函数

```lua
local active = exports['JK_advancedcam']:IsActive()
local cam = exports['JK_advancedcam']:GetCamera()
local pos = exports['JK_advancedcam']:GetPosition()
exports['JK_advancedcam']:Toggle()
exports['JK_advancedcam']:Close()
```

---

**JK Team** © 2026
