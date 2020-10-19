### Assimp
assimp-5.0.0.zipを展開するとできる「assimp-5.0.0」フォルダを「<BASE_DIR>\lib\」フォルダに移動する。
Toolsコマンドプロンプトで「<BASE_DIR>\lib\assimp-5.0.0」フォルダに移動し、以下のコマンドを実行する。

~~~
cd assimp-5.0.0
SET CMAKE_BIN=<BASE_DIR>\tools\cmake-3.16.3-win64-x64\bin\cmake.exe
SET SOURCE_DIR=.
SET GENERATOR=Visual Studio 15 2017
SET BINARIES_DIR="./BINARIES/x64"
SET CMAKE_GENERATOR=Visual Studio 15 2017
SET CMAKE_GENERATOR_INSTANCE=C:\Program Files (x86)\Microsoft Visual Studio\2017\Community
%CMAKE_BIN% CMakeLists.txt -G "%GENERATOR%" -A x64 -D CMAKE_GENERATOR_INSTANCE="%CMAKE_GENERATOR_INSTANCE%" -D CMAKE_GENERATOR="%CMAKE_GENERATOR%" -S %SOURCE_DIR% -B %BINARIES_DIR%
%CMAKE_BIN% --build %BINARIES_DIR% --config debug
%CMAKE_BIN% --build %BINARIES_DIR% --config release
~~~

コマンド実行後に、
`<BASE_DIR>\lib\assimp-5.0.0\BINARIES\x64\include\assimp\config.h`
を
`<BASE_DIR>\lib\assimp-5.0.0\include\assimp\config.h`
にコピーする。

ビルドが成功すると「assimp-5.0.0\BINARIES\x64\code」フォルダ下の「Release」、「Debug」フォルダに、以下のassimpのライブラリファイルが作成される。
- Release
   - assimp-vc141-mt.lib
   - assimp-vc141-mt.dll
- Debug
    - assimp-vc141-mtd.lib
    - assimp-vc141-mtd.dll
    - assimp-vc141-mtd.pdb

### Autodesk FBX SDK
Autodesk_FBX_Review_Win_64bit.exeを実行し、所定の場所(通常は「C:\Program Files\Autodesk\FBX\FBX SDK\2019.5」)にインストールする。

### CGFormatExt4KVS
CGFormatExt4KVS.zipファイルを展開してできる「CGFormatExt4KVS」フォルダを「<BASE_DIR>\」フォルダに移動する。
環境変数「CGFORMAT_EXT4KVS_SHADER_DIR」として、「<BASE_DIR>\CGFormatExt4KVS\Lib」フォルダのフルパスを設定する。
「CGFormatExt4KVS」フォルダにある「kvsmake_libs.vc.conf_template」を「kvsmake_libs.vc.conf」としてコピーした後、「kvsmake_libs.vc.conf」内の「FBX_SDK_DIR」(FBX SDKのインストール先パスは、通常は半角スペースを含むため、「” ”」で括ること)と 「ASSIMP_DIR」にそれぞれライブラリのパスを設定する。
  Toolsコマンドプロンプトで「<BASE_DIR>\CGFormatExt4KVS\Lib」フォルダに移動し、以下のコマンドを実行する。

~~~
kvsmake -g LibCGFormatExt4KVS
kvsmake lib
~~~

コマンド実行が成功すると、「<BASE_DIR>\CGFormatExt4KVS\Lib」フォルダに「LibCGFormatExt4KVS.lib」が作成される。

続いて、Toolsコマンドプロンプトで「<BASE_DIR>\CGFormatExt4KVS\App\ShaderTest」フォルダに移動し、一つ上の階層の「App」フォルダにある「kvsmake.vc.conf」をコピーしてくる。
以下のコマンドを実行する。

~~~
kvsmake -G
copy ..\kvsmake.vc.conf .
kvsmake
~~~

コマンド実行が成功すると、ShaderTest.exeが作成される。実行には、以下のDLLファイルが必要となるので、各ライブラリからコピーしてくる。
- assimp-vc141-nt.dll
- freeglut.dll
- glew32.dll

App以下にある他のフォルダも同じ手順でビルドできる。実行ファイル名は”フォルダ名”+”.exe”となる。
