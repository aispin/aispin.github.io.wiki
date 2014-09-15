# Update mac's svn

经过谷歌和百度N次后，终于搞定SVN的升级，Intellij Idea和Xcode5.1都可以正常使用。

### 步骤

1. 下载Subverion的Max安装版。（推荐。使用其他brew和port都试过，没有成功）

    http://www.wandisco.com/subversion/download#osx

2. 按操作步骤安装完成，注意最后一步时，需要手动把SVN的路径加到PATH中，这里的说明有点问题，应该是编辑~/.bash_profile文件，添加svn路径。

3. 修改XCODE默认的svn路径
    
  参考：http://stackoverflow.com/questions/19177699/using-svn-1-8-3-with-xcode-5。
  我的操作步骤是：

  ``` bash
  cd /Applications/Xcode.app/Contents/Developer/usr/bin/ #进入xcode存放svn命令的子目录  
  mkdir backupsvn #创建备份目录  
  mv svn* backupsvn/ #把旧的svn相关文件移动到备份目录  
  ln -s /opt/subversion/bin/svn* ./ #把新的SVN文件复制到当前目录  
  ```
4. 操作完成，重启后IDEA和Xcode中的SVN都OK了。