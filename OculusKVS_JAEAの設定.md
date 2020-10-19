### Oculus SDK
ovr_sdk_win_1.30.0_public.zipを展開して生成される「ovr_sdk_win_1.30.0_public」フォルダを、「<BASE_DIR>\lib」フォルダにコピーする。
最初から「LibOVR.lib」ファイルが含まれているので、ビルドする必要はない。

### OculusKVS_JAEA
OculusKVS_JAEA.zipを展開してできる「OculusKVS_JAEA」フォルダを「<BASE_DIR>\」フォルダに移動する。
「<BASE_DIR>\OculusKVS_JAEA」フォルダにある「CMakeLibs_GL.conf_template」を「CMakeLibs_GL.conf」に、「kvsmake_libs.vc.conf_template」を「kvsmake_libs.vc.conf」にそれぞれコピーする。その後、「kvsmake_libs.vc.conf」内の下記の変数にそれぞれ適切にパスを設定する。

|環境変数 | 内容|
|-----|-----|
|OCULUS_SDK_DIR | Oculus SDKのインストール先パス|
|FBX_SDK_DIR | FBX SDKのインストール先パス|
|ASSIMP_DIR | Assimpのインストール先パス|
|CGFORMAT_EXT4KVS_DIR | CGFormatExt4KVSの「Lib」フォルダのパス|

  Toolsコマンドプロンプトで「<BASE_DIR>\OculusKVS_JAEA」フォルダに移動し、以下のコマンドを実行する。

~~~
.\build_lib.bat
~~~

imguiを含めた「Lib」フォルダ内のビルドが行われ、「<BASE_DIR>\oculuskvs_jaea\Lib」フォルダ内に「Lib.lib」が作成される。
続いて、Toolsコマンドプロンプトで「<BASE_DIR>\OculusKVS_JAEA」フォルダにて、以下のコマンドを実行する。

~~~
.\build_app.bat ObjectTest
~~~

コマンドが成功すると、「App\ObjectTest\ObjectTest.exe」が作成される。実行には、以下のDLLファイルが必要となるので、各ライブラリからコピーする。
- assimp-vc141-nt.dll (CGFormatExt4KVSのライブラリ「LibCGFormatExt4KVS.lib」をリンクした場合)
- freeglut.dll
- glew32.dll

「App」フォルダ以下にある他のフォルダも同じ手順でビルドできる。「kvsmake.vc.conf」が存在しない場合は、「App\」フォルダにある「kvsmake.vc.conf_template」または「kvsmake.vc.conf_template_CGFormatExt4KVS」(CGFormatExt4KVSを使用する場合)をコピーし、ファイル名を「kvsmake.vc.conf」に変更する。その後、build_app.batを実行する。