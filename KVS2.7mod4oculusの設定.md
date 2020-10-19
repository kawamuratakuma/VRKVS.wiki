###  FreeGLUT
freeglult-MSVC-3.0.0-2-mp.zipを展開して作成される「freeglut」フォルダを、「<BASE_DIR>\lib\」フォルダに移動する。
環境変数「KVS_GLUT_DIR」として、「<BASE_DIR>\lib\freeglut」フォルダのフルパスを設定する。
「freeglut」フォルダの配下で、「lib\x64」フォルダにある「freeglut.lib」を、「lib」フォルダに「glut32.lib」のファイル名でコピーする。

### GLEW
glew-2.1.0-win32.zipを展開して作成される「glew-2.1.0」フォルダを「<BASE_DIR>\lib\」フォルダに移動する。
環境変数「KVS_GLEW_DIR」として、「<BASE_DIR>\lib\glew-2.1.0」フォルダのフルパスを設定する。
「glew-2.1.0」フォルダの配下で、「lib\Release\x64」フォルダにある「glew32.lib」および「glew32s.lib」を、ファイル名はそのままに「lib」フォルダにコピーする。

### KVS2.7mod4oculus
KVS2.7mod4oculus.zipを展開してできる「KVS2.7mod4oculus」フォルダを「<BASE_DIR>\」フォルダに移動する。
環境変数「KVS_DIR」として、「<BASE_DIR>\lib\kvs」フォルダのフルパスを設定する。
  Toolsコマンドプロンプトで「<BASE_DIR>\KVS2.7mod4oculus」フォルダに移動し、以下のコマンドを実行する。
<br>
`nmake`
<br>
`nmake install`

「<BASE_DIR>\lib\kvs」フォルダ(KVS_DIR環境変数で設定したフォルダ)以下にKVS2.7mod4oculusの開発用ファイル一式がインストールされる。
環境変数「Path」に「<BASE_DIR>\lib\kvs\bin」フォルダのフルパスを追加する。
