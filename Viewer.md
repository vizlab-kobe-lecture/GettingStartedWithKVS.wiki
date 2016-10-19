# 4. ビューワ
KVSでは、表示対象となるデータをオブジェクトとして管理し、それをどのように描画するか（描画手法）を決める部品であるレンダラーを用いて可視化アプリケーションを構築します。ここでは、可視化プログラムを作成する際に基盤となるビューワの構成について、例を示しながら説明します。

まず、本演習問題用のディレクトリを作成します。Workディレクトリに移動し、その直下に「Prac4」という名前のディレクトリを作成した後、そこに移動してください。

```
$ cd ~/Work
$ mkdir Prac4
$ cd Prac4
```

## 4.1 アプリケーションとスクリーン
KVSを使った可視化アプリケーションは、ビューワ全体を管理するアプリケーションクラスと、表示する画面を管理するスクリーンクラスの2つから構成されます。ここでは、これらのクラスの使い方について説明します。Prac4ディレクトリの直下に「4.1」という名前のディレクトリを作成し、そこに移動してください。

```
$ cd ~/Work/Prac4
$ mkdir 4.1
$ cd 4.1
```

まず、ソースコードファイルを作成します。以下の内容で「main.cpp」という名前のファイルを作成してください。

```c++
int main( int argc, char** argv )
{
    return 0;
}
```

アプリケーションクラス（kvs::glut::Application）とスクリーンクラス（kvs::glut::Screen）を利用するために、main.cppの先頭に以下のコードを追加してください。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
```

### アプリケーションクラスの定義
まずは、アプリケーションクラス（kvs::glut::Application）を定義します。アプリケーションクラスは、プログラム中に一つしか定義することができません。main関数の最初に定義し、ビューワのメインループを発行するrunメソッドをプログラムの最後で実行します。

```c++
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );
    // do something
    return app.run();
}
```

### スクリーンクラスの定義
次に、スクリーンクラス（kvs::glut::Screen）を定義します。アプリケーションクラス定義後に、スクリーンクラスを定義します。スクリーンクラスは複数定義することができます。定義した数だけウィンドウ（スクリーン）が開きます。スクリーンクラスは、コンストラクタの引数にアプリケーション変数のポインタを指定し、そのあとで、showメソッドを実行することで、ウィンドウを表示します。

```c++
kvs::glut::Screen screen( &app );
screen.show();
```

先のmain.cppを以下のように修正し、動作を確認します。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    kvs::glut::Screen screen( &app );
    screen.show();

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行し何も表示されない空のウィンドウが起動することを確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./4.1
```

## 4.2 オブジェクトの表示
可視化の対象となるオブジェクトを読み込み、ビューワに表示する方法について説明します。Prac4ディレクトリの直下に「4.2」という名前のディレクトリを作成し、そこに移動してください。

```
$ cd ~/Work/Prac4
$ mkdir 4.2
$ cd 4.2
```

以下の内容で「main.cpp」という名前のファイルを作成してください。4.1で作成したプログラムと同じですので、それをコピーして利用しても構いません。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    kvs::glut::Screen screen( &app );
    screen.show();

    return app.run();
}
```

ここでは、KVS.dataに含まれるサンプルデータ（bunny.ply）を使います。bunny.plyはPLY形式で記述されたポリゴンデータで、KVSでサポートされている形式なので、ポリゴンデータ読み込みクラス（kvs::PolygonImporter）を使って読み込むことができます。まずは、必要なヘッダファイルをインクルードします。

```c++
#include <kvs/PolygonObject>
#include <kvs/PolygonImporter>
```

そして、以下のようにして、サンプルデータ（bunny.ply）を読み込みます。bunny.plyは、~/Project/KVS.data/に保存されていることを前提としています。

```c++
kvs::PolygonObject* object = new kvs::PolygonImporter( "~/Project/KVS.data/bunny.ply" );
```

作成したオブジェクトを、kvs::glut::ScreenクラスのregisterObjectメソッドを使ってスクリーンに登録します。オブジェクトの読み込み時に、newによってメモリ確保していますが、スクリーンに登録されたオブジェクトはKVSが管理するので、deleteによるメモリの開放処理は必要ありません。

```c++
screen.registerObject( object );
```

main.cppを以下のように修正し、動作を確認します。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/PolygonObject>
#include <kvs/PolygonImporter>

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    kvs::glut::Screen screen( &app );
    screen.show();

    kvs::PolygonObject* object = new kvs::PolygonImporter( "~/Project/KVS.data/bunny.ply" );
    screen.registerObject( object );

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行しサンプルデータのbunnyがウィンドウに表示されていることを確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./4.2
```

表示されているオブジェクトはマウスで操作することが可能です。画面上で、マウスの左ボタンをドラッグすると回転、コントロールキーを押しながらドラッグすると平行移動、シフトキーを押しながらドラッグすると拡大・縮小することができます。これらの機能は、あらかじめスクリーンクラス内に実装されているため、利用者が改めて実装する必要はありません。

## 4.3 レンダラーの指定
可視化対象となるオブジェクトに対して、レンダラーを指定することで、描画に関するパラメータを設定することができます。Prac4ディレクトリの直下に「4.3」という名前のディレクトリを作成し、そこに移動してください。

```
$ cd ~/Work/Prac4
$ mkdir 4.3
$ cd 4.3
```

以下の内容で「main.cpp」という名前のファイルを作成してください。4.2で作成したプログラムと同じですので、それをコピーして利用しても構いません。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/PolygonObject>
#include <kvs/PolygonImporter>

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    kvs::glut::Screen screen( &app );
    screen.show();

    kvs::PolygonObject* object = new kvs::PolygonImporter( "~/Project/KVS.data/bunny.ply" );
    screen.registerObject( object );

    return app.run();
}
```

ここでは、ポリゴンオブジェクト向けの標準レンダラーであるkvs::PolygonRendererクラスを利用します。以下のようにヘッダファイルを追加してください。

```c++
#include <kvs/PolygonRenderer>
```

次に、kvs::PolygonRendererクラスを定義します。同時に、このクラスが持ついくつかのメソッドを使ってレンダリング時のオプションを指定します。

```c++
kvs::PolygonRenderer* renderer = new kvs::PolygonRenderer();
renderer->disableShading(); // シェーディングを無効にする。
renderer->enableAntiAliasing(); // アンチエイリアシングを有効にする。
renderer->enableTwoSideLighting(); // 両面ライティングを有効にする。
```

最後に、作成したレンダラーを対応するオブジェクトと一緒にスクリーンに登録します。

```c++
screen.registerObject( object, renderer );
```

main.cppを以下のように修正し、動作を確認します。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/PolygonObject>
#include <kvs/PolygonImporter>
#include <kvs/PolygonRenderer>

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    kvs::glut::Screen screen( &app );
    screen.show();

    kvs::PolygonObject* object = new kvs::PolygonImporter( "~/Project/KVS.data/bunny.ply" );

    kvs::PolygonRenderer* renderer = new kvs::PolygonRenderer();
    renderer->disableShading(); // シェーディングを無効にする。
    renderer->enableAntiAliasing(); // アンチエイリアシングを有効にする。
    renderer->enableTwoSideLighting(); // 両面ライティングを有効にする。

    screen.registerObject( object, renderer );

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行しサンプルデータbunnyの表示の変化を確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./4.3
```

kvs::PolygonRendererクラスの代わりに、kvs::glsl::PolygonRendererクラスを使うとシェーダを使ったレンダリングが可能となります。例えば、以下のようにしてレンダラーを作成し、スクリーンに登録するとフォンシェーディングを使ったレンダリングができます。

```c++
float ka = 0.3f; // ambient coefficient
float kd = 0.5f; // diffuse coefficient
float ks = 0.8f; // specular coefficient
float s = 100.0f; // shininess
kvs::glsl::PolygonRenderer* rendere = new kvs::glsl::PolygonRenderer();
renderer->setShader( kvs::Shader::Phong( ka, kd, ks, s ) );
```
