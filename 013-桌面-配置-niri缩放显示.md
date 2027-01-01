# niri 缩放显示

## 1. 备份 niri 配置

```bash
cp -n ~/.config/niri/config.kdl ~/.config/niri/config.kdl.bak
```

## 2. 配置 1080p 显示

```kdl
//////////////////////////////
// 显示：eDP-1 使用 1920x1080@165.004，scale 1.25
//////////////////////////////
output "eDP-1" {
    mode "1920x1080@165.004"
    scale 1.25
}
```
