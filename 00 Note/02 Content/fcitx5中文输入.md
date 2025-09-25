tag: #debian 

# 问题描述

`fcitx5`在通过`startx`命令下部分应用无法输入中文

    debian+dwm
    fcitx5 fcitx5-rime fcitx5-chinese-addon 

# 解决方式

1. #### 参考[fcitx5配置](https://wiki.archlinuxcn.org/wiki/Fcitx5?rdfrom=https%3A%2F%2Fwiki.archlinux.org%2Findex.php%3Ftitle%3DFcitx5_%28%25E7%25AE%2580%25E4%25BD%2593%25E4%25B8%25AD%25E6%2596%2587%29%26redirect%3Dno "fcitx5配置")

2. #### 在~/.profile下写入如下配置
  ```
  export XMODIFIERS=@im=fcitx
  export GTK_IM_MODULE=fcitx
  export QT_IM_MODULE=fcitx
  ```

3. #### 注意：通过startx方式启动xorg服务并将如下内容写入 /etc/enviroment 的方式，fcitx5并不会读取QT相关配置。原因暂不可知
  ```
  XMODIFIERS DEFAULT=\@im=fcitx
  GTK_IM_MODULE DEFAULT=fcitx
  QT_IM_MODULE DEFAULT=fcitx
  ```

4. 通过dm管理器启动下会读取~/.profile文件内容，且在obsidian、typora、及vscode等软件中能够写入中文。
   
    #### 安装 `lightdm`

  > ```sudo apt install lightdm```

5. #### 创建dwm.desktop并复制到/usr/share/xsessions/目录下
  ```
  [Desktop Entry]
  Encoding=UTF-8
  Name=Dwm
  Comment=Dynamic window manager
  Exec=dwm
  Icon=dwm
  Type=XSession
  ```