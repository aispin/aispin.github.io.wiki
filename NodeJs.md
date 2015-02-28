### npm install时报MSBuild VS版本错误

可以指定node-gyp所使用的vs版本

1. Add the path to vcbuild.exe to your PATH environment variable then run the following
2. npm install -g node-gyp
3. node-gyp configure --msvs_version=2012
4. node-gyp build
5. npm install -g socket.io --msvs_version=2012