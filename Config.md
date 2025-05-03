detect:  # 检测哪些内容来判断/What to detect to determine  
  move-rotation: true  # 视角移动  
  move-position: true  # 水平位置移动/Detects horizontal position movement only（可能误判/possible miscalculation）  
  chat: true  # 发送聊天  
  command: true  # 发送指令  
  mouse-click: true  # 鼠标点击  
  
move-sensitivity: 0.1  # 水平位移的灵敏度（单位为方块/The unit is the block）（防止误判/for preventing miscalculation）  
  
afk-check-interval: 300  # AFK检测间隔（秒/seconds）  
afk-placeholder: "&o&8[AFK]"  # %isAFK% 占位符显示内容  
afk-god-mode: true  # 玩家AFK时是否无敌  
  
msg-afk-self: "&e你挂机了。"  
msg-afk-broadcast: "&7%player% 挂机了。"  
msg-back-self: "&a欢迎回来！"  
msg-back-broadcast: "&7%player% 回来了。"