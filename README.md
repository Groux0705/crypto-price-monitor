# Crypto Price Monitor for macOS

一个基于 Hammerspoon 的加密货币价格监控工具，可以在 macOS 菜单栏实时显示加密货币价格。

## 功能特点

- 🪙 **菜单栏实时显示**：在 macOS 顶部菜单栏显示加密货币价格
- 🔄 **自动刷新**：支持自定义刷新间隔（当前设置为10秒）
- 📊 **多数据源支持**：支持 CoinGecko 和 DexScreener API
- 🎯 **智能价格格式化**：根据价格范围自动选择最合适的显示格式
- 📈 **涨跌指示**：显示24小时价格变化和趋势图标
- ⚙️ **可配置显示**：支持紧凑和详细两种显示模式
- 🌐 **多链支持**：特别优化了 Solana 链代币支持

## 当前监控的代币

- `7QSz4ipawPzodiqKTMV7Axp3Fcce4ooto2VVmR9Jpump` (Solana)
- `9raUVuzeWUk53co63M4WXLWPWE4Xc6Lpn7RS9dnkpump` (Solana)

## 安装要求

- macOS 系统
- [Hammerspoon](https://www.hammerspoon.org/) 应用

## 安装步骤

### 1. 安装 Hammerspoon

```bash
brew install --cask hammerspoon
```

### 2. 配置文件

将项目文件复制到 Hammerspoon 配置目录：

```bash
# 创建配置目录
mkdir -p ~/.hammerspoon

# 复制配置文件
cp crypto-config.lua ~/.hammerspoon/
cp crypto-price.lua ~/.hammerspoon/
```

### 3. 创建或编辑 init.lua

在 `~/.hammerspoon/init.lua` 文件中添加：

```lua
-- 加载加密货币价格监控模块
require("crypto-price")

hs.alert.show("Hammerspoon 配置已加载")
```

### 4. 启动 Hammerspoon

```bash
open /Applications/Hammerspoon.app
```

首次启动时需要在系统设置中给予 Hammerspoon 辅助功能权限。

## 配置说明

### 基本配置

编辑 `crypto-config.lua` 文件可以自定义：

- **刷新间隔**：`refreshInterval = 10` (秒)
- **显示格式**：`displayFormat = "detailed"` 或 `"compact"`
- **API 提供商**：`apiProvider = "dexscreener"` 或 `"coingecko"`

### 添加新代币

在 `crypto-config.lua` 的 `tokens` 数组中添加代币合约地址：

```lua
tokens = {
    "7QSz4ipawPzodiqKTMV7Axp3Fcce4ooto2VVmR9Jpump",
    "9raUVuzeWUk53co63M4WXLWPWE4Xc6Lpn7RS9dnkpump",
    "YOUR_TOKEN_CONTRACT_ADDRESS", -- 添加新的代币地址
},
```

## 使用方法

1. **查看价格**：菜单栏会显示代币价格
2. **详细信息**：点击菜单栏图标查看详细信息
3. **手动刷新**：在下拉菜单中选择 "🔄 刷新数据"
4. **重新加载配置**：修改配置后选择 "⚙️ 重新加载配置"
5. **切换显示模式**：在菜单中选择 "🔀 详细显示" 或 "🔀 紧凑显示"

## 文件说明

- `crypto-config.lua` - 配置文件，包含代币列表、刷新间隔等设置
- `crypto-price.lua` - 主程序模块，处理价格获取和显示逻辑
- `README.md` - 项目说明文档

## 数据源

- **DexScreener API**：用于获取 DEX 代币价格数据
- **CoinGecko API**：用于获取主流加密货币价格数据

## 注意事项

- DexScreener 主要用于 DEX 交易数据，价格可能与 CEX 有轻微差异
- 过于频繁的刷新可能会增加网络请求和电池消耗
- 确保网络连接正常以获取实时价格数据

## 故障排除

1. **价格不显示**：检查网络连接和代币合约地址是否正确
2. **刷新失败**：尝试重新加载配置或重启 Hammerspoon
3. **权限问题**：确保在系统设置中给予 Hammerspoon 必要权限

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！
