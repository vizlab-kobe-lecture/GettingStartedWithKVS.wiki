# 6. ボリュームデータの可視化
ボリュームオブジェクトを描画する場合、いったん幾何オブジェクトに変換してから描画する方法（間接法）と、直接画像データを生成する方法（直接法）があります。間接法では、ボリュームオブジェクトの種類や目的に応じて幾何オブジェクトに変換します。たとえば、スカラ場のボリュームオブジェクトに対して等値面（ポリゴンオブジェクト）を抽出し描画する方法や、ベクトル場に対して流線（線分オブジェクト）を計算し描画する方法などがあります。一方、直接法は、ボリュームオブジェクトから断片的な情報を抽出して描画する間接法とは異なり、ボリュームオブジェクトを半透明の雲のように表現することで内部構造を含めた全体的な特徴を表現することができます。一般に「ボリュームレンダリング」といった場合には、この直接法のことを指すことが多いです。ここでは、間接法の例として等値面可視化、直接法の例としてレイキャスティングレンダリングを行う簡単な可視化アプリケーションを作成します。

まず、本演習問題用のディレクトリを作成します。Workディレクトリに移動し、その直下に「Ex6」という名前のディレクトリを作成した後、そこに移動してください。

```
$ cd ~/Work
$ mkdir Ex6
$ cd Ex6
```

## 6.1 等値面可視化
ボリュームデータから等値面を抽出し、それをポリゴンオブジェクトとして可視化するプログラムを作成します。Ex6ディレクトリの直下に「6.1」という名前のディレクトリを作成し、そこに移動してください。

```
$ cd ~/Work/Ex6
$ mkdir 6.1
$ cd 6.1
```

以下の内容で「main.cpp」という名前のファイルを作成してください。ここでは、可視化プログラムを作成するので、あらかじめ、アプリケーションクラスとスクリーンクラスを準備しておきます。

```c++
#include <kvs/Application>
#include <kvs/Screen>

int main( int argc, char** argv )
{
    kvs::Application app( argc, argv );
    kvs::Screen screen( &app );
    screen.show();

    return app.run();
}
```

### データの読み込み
ここでは、コマンドライン引数で指定されたデータを読み込みます。指定するデータは、KVS.dataに保存されているボリュームデータlobster.fldとします。このデータ（拡張子がfldのデータ）は、汎用可視化ソフトウェアAVSがサポートする構造格子型ボリュームデータです。KVSでは、kvs::StructuredVolumeImporterクラスを使って、以下のように直接読み込むことができます。

```c++
#include <kvs/StructuredVolumeObject>
#include <kvs/StructuredVolumeImporter>
```

```c++
kvs::StructuredVolumeObject* volume = new kvs::StructuredVolumeImporter( argv[1] );
```

kvs::StructuredVolumeImporterクラスのコンストラクタに、読み込むファイルの名前を指定します。ここでは、コマンドライン引数の第一引数にファイル名が指定されていることを前提としています。

### 等値面の抽出
ボリュームデータとして空間中に定義されるスカラ場に対して、閾値となる数値を指定した時に、その数値を持つ点の集合として表現される曲面のことを等値面と言います。簡単な例を2次元平面で考えると、地図上に表記されている等高線が理解しやすいと思います。等高線は、同じ高さを持つ点の集合が線分として地図上に描画されたもので、等値線とも呼ばれます。天気図上に記載されている等気圧線も等値線の一つです。等値面は、これらの等値線を3次元に拡張したものと理解することができます。

ボリュームデータ、特に、構造格子型ボリュームデータから等値面を抽出する方法として、1987年に発表された[Marching Cubes](https://en.wikipedia.org/wiki/Marching_cubes)という方法が有名です。この方法では、構造格子型ボリュームオブジェクトを構成する立方体格子に対して、6つの格子点上に定義されるスカラ値と指定される閾値となるスカラ値から、その格子内に生成される等値面を複数の三角形パッチで表現します。このとき、生成される等値面パターンが256通り（対称性を考慮すると15通り）で表されることを利用して、格子単位で順にパターンテーブル参照によって高速に等値面を生成することができます。

KVSでは、このMarching Cubesを実装したkvs::Isosurfaceというクラスを提供しています。このクラスを利用してボリュームオブジェクトから等値面をポリゴンオブジェクトとして抽出することができます。以下に、その利用例を示します。

```c++
#include <kvs/Isosurface>
```

```c++
const double i = ( volume->maxValue() + volume->minValue() ) * 0.5;
const kvs::PolygonObject::NormalType n = kvs::PolygonObject::VertexNormal;
const bool d = false;
const kvs::TransferFunction t( 256 );
kvs::PolygonObject* object = new kvs::Isosurface( volume, i, n, d, t );
```

kvs::Isosurfaceクラスのコンストラクタには、ボリュームオブジェクトへのポインタ（volume）、閾値（i）、生成されるポリゴンオブジェクトの法線ベクトルの種類（n）、重複する頂点を削除するかしないかを決めるフラグ（d）、伝達関数（t）を順に指定します。閾値は、ボリュームオブジェクトが持つスカラ値の最大・最小の範囲内で指定する必要があります。ここでは、最小値と最大値との中間の値を指定しています。法線ベクトルの種類は、頂点ごとに法線ベクトルを設定するkvs::PolygonObject::VertexNormalとポリゴンごとに法線ベクトルを設定するkvs::PolygonObject::PolygonNormalのどちらかを指定します。重複頂点の削除フラグは、falseを指定すると重複する頂点を削除します。伝達関数については、次に説明します。

### 伝達関数
伝達関数は、ボリュームオブジェクトを構成している格子点上に定義されているスカラ値を色の情報に変換するために利用される関数です。KVSでは、伝達関数は、色関数と不透明度関数の2つの関数から構成されています。

#### 色関数
色関数は、スカラ値を横軸に、色値を縦軸にする平面上に設定される関数です。色値は、R値（赤成分）、G値（緑成分）またはB値（青成分）から構成されるので、実際には3つ関数になります。KVSでは、kvs::ColorMapというクラスを使って色関数を設定することができます。以下に、例を示します。

```c++
#include <kvs/ColorMap>
```

```c++
kvs::ColorMap cmap( 256 );
cmap.create();
```

KVSでは、色関数は離散化されそのデータ値が管理されています。コンストラクタでは、このときの階調数を指定します。そして、特に色に関する設定をせずに、createメソッドを呼び出した時は、5.1で作成したレインボーカラーマップ（デフォルト色関数）が適用されます。色を指定して、独自の色関数を作成する場合は、例えば、以下のようにして作成することができます。ここでは、青から白、そして赤に変化するカラーマップを作成しています。指定する点と点の間の色値は、RGB色空間上で線形補間により計算されます。

```c++
kvs::ColorMap cmap( 256 );
cmap.addPoint(   0, kvs::RGBColor(   0,   0, 255 ) ); //   0番目（スカラ値が最小）に対応する色を青にする。
cmap.addPoint( 128, kvs::RGBColor( 255, 255, 255 ) ); // 128番目（スカラ値が中間）に対応する色を白にする。
cmap.addPoint( 255, kvs::RGBColor( 255,   0,   0 ) ); // 255番目（スカラ値が最大）に対応する色を赤にする。
cmap.create();
```

もし、スカラ値の範囲を実数値で指定した場合、以下のようにして、実際のスカラ値を指定して、色を設定することができます。以下の例では、スカラ値の範囲を0.0〜1.0に指定して、カラーマップを作成しています。

```c++
kvs::ColorMap cmap( 256 );
cmap.setRange( 0.0, 1.0 );
cmap.addPoint( 0.0, kvs::RGBColor(   0,   0, 255 ) ); // スカラ値0.0に対応する色を青にする。
cmap.addPoint( 0.5, kvs::RGBColor( 255, 255, 255 ) ); // スカラ値0.5に対応する色を白にする。
cmap.addPoint( 1.0, kvs::RGBColor( 255,   0,   0 ) ); // スカラ値1.0に対応する色を赤にする。
cmap.create();
```

#### 不透明度関数
次に、不透明度関数について説明します。不透明度関数は、スカラ値を横軸に、不透明度値を縦軸にする平面上に設定される関数です。KVSでは、kvs::OpacityMapというクラスを使って色関数を設定することができます。以下に、例を示します。

```c++
#include <kvs/OpacityMap>
```

```c++
kvs::OpacityMap omap( 256 );
omap.create();
```

不透明度関数も、基本的には色関数と同じ構造を持っています。そして、特に不透明度に関する設定をせずに、createメソッドを呼び出した時は、スカラ値の最小値に対応する不透明度を0.0、最大値に対応する不透明度を1.0として、その間を直線で結ぶ関数（デフォルト不透明度関数）が設定されます。色関数の場合と同じように、不透明度を指定して、独自の不透明度関数を作成することもできます。例えば、以下のようにして作成することができます。指定する点と点の間の不透明度は線形補間により計算されます。

```c++
kvs::OpacityMap omap( 256 );
omap.addPoint(   0, 0.0 ); //   0番目（スカラ値が最小）に対応する不透明度を0.0にする。
omap.addPoint( 128, 0.1 ); // 128番目（スカラ値が中間）に対応する不透明度を0.1にする。
omap.addPoint( 255, 1.0 ); // 255番目（スカラ値が最大）に対応する不透明度を1.0にする。
omap.create();
```

色関数の場合と同様に、スカラ値の範囲を実数値で指定することもできます。以下のようにして、実際のスカラ値を指定して、不透明度を設定することができます。以下の例では、スカラ値の範囲を0.0〜1.0に指定して、不透明度関数を作成しています。

```c++
kvs::OpacityMap omap( 256 );
omap.setRange( 0.0, 1.0 );
omap.addPoint( 0.0, 0.0 ); // スカラ値0.0に対応する不透明度を0.0にする。
omap.addPoint( 0.5, 0.1 ); // スカラ値0.5に対応する不透明度を0.1にする。
omap.addPoint( 1.0, 1.0 ); // スカラ値1.0に対応する不透明度を1.0にする。
omap.create();
```

#### 伝達関数
これらの色関数と不透明度関数を使って、以下のようにして伝達関数を設定することができます。

```c++
kvs::TransferFunction tfunc( cmap, omap );
```

色関数または不透明度関数それぞれを単独で設定することもできます。このとき、設定していない関数については、デフォルト関数が設定されます。

```c++
kvs::TransferFunction tfunc( cmap );
```

```c++
kvs::TransferFunction tfunc( omap );
```

また、以下のようにして階調数を指定して設定した場合、色関数と不透明度関数ともにディフォルト関数が設定されます。

```c++
kvs::TransferFunction tfunc( 256 );
```

先に示した例では、このデフォルト伝達関数を指定しています。ただし、現在のKVSの等値面抽出クラスkvs::Isosurfaceでは、伝達関数に含まれる2つの関数のうち、不透明度関数は使われていません。等値面として抽出されるポリゴンオブジェクトに対して、指定される閾値と色関数から計算される色が割り当てられます。

## 等値面の表示
それでは、抽出した等値面をポリゴンオブジェクトとして可視化するプログラムを作成します。先に作成したmain.cppを以下のように修正してください。

```c++
#include <kvs/Application>
#include <kvs/Screen>
#include <kvs/StructuredVolumeObject>
#include <kvs/StructuredVolumeImporter>
#include <kvs/Isosurface>

int main( int argc, char** argv )
{
    kvs::Application app( argc, argv );
    kvs::Screen screen( &app );
    screen.show();

    kvs::StructuredVolumeObject* volume = new kvs::StructuredVolumeImporter( argv[1] );

    const double i = ( volume->maxValue() + volume->minValue() ) * 0.5;
    const kvs::PolygonObject::NormalType n = kvs::PolygonObject::VertexNormal;
    const bool d = false;
    const kvs::TransferFunction t( 256 );
    kvs::PolygonObject* object = new kvs::Isosurface( volume, i, n, d, t );

    screen.registerObject( object );

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行し、ロブスターデータの等値面が表示されることを確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./6.1 ~/Project/KVS.data/lobster.fld
```

## 6.2 ボリュームレンダリング
ボリュームデータを直接可視化するプログラムを作成します。Ex6ディレクトリの直下に「6.2」という名前のディレクトリを作成し、そこに移動してください。

```
$ cd ~/Work/Ex6
$ mkdir 6.2
$ cd 6.2
```

以下の内容で「main.cpp」という名前のファイルを作成してください。あらかじめ、アプリケーションクラスとスクリーンクラスを準備しておきます。また、先ほどと同様に、可視化するデータは引数で指定することにします。

```c++
#include <kvs/Application>
#include <kvs/Screen>
#include <kvs/StructuredVolumeObject>
#include <kvs/StructuredVolumeImporter>

int main( int argc, char** argv )
{
    kvs::Application app( argc, argv );
    kvs::Screen screen( &app );
    screen.show();

    kvs::StructuredVolumeObject* volume = new kvs::StructuredVolumeImporter( argv[1] );

    return app.run();
}
```

### レイキャスティング
レイキャスティング法は、画素ごとに定義される視線に沿って輝度値方程式と呼ばれる積分方程式を解くことによって対応する輝度値（色）を計算し、画像データを生成する手法です。1988年に粒子発光モデルに基づくボリュームデータの直接レンダリング手法が発表されて以来、数多くの手法が提案されてきました。

KVSでは、これらの手法のうち最も基本的な手法であるレイキャスティング法と、それをGPUを使って高速化した手法、さらに最近では、レイキャスティング法を基にした手法のボトルネックを解消して、複雑な形状のボリュームデータに対しても対話的な可視化を実現する粒子レンダリング法などを提供しています。ここでは、ボリュームレンダリングの基本的な手法であるレイキャスティング法を使った可視化プログラムを作成します。KVSでは、レイキャスティング法は、kvs::RayCastingRendererというレンダラークラスとして提供されています。以下にその利用例を示します。

```c++
#include <kvs/RayCastingRenderer>
```

```c++
kvs::TransferFunction tfunc( 256 )
kvs::RayCastingRenderer* renderer = new kvs::RayCastingRenderer();
renderer->setTransferFunction( tfunc );
renderer->enableLODControl();
```

上の例では、デフォルト伝達関数を設定していますが、何も設定をしなかった場合は、デフォルト伝達関数が適用されるようになっていますので、この場合設定する必要はありません。enableLODControlメソッドは、レンダリング時の詳細度制御（Level-of-Detail）を有効にするためのメソッドです。これを有効にした場合、レンダリング時にマウスでの視点変更などが発生した場合に、その変更の最中は粗い画質でレンダリングを行い、変更が終了した時点で高画質でのレンダリングを行います。

レンダラーの設定ができれば、スクリーンクラスのregisterObjectメソッドにオブジェクトとともに登録して可視化します。main.cppを以下のように修正し、コンパイルが終了した後、プログラムを実行し動作を確認してください。

```c++
#include <kvs/Application>
#include <kvs/Screen>
#include <kvs/StructuredVolumeObject>
#include <kvs/StructuredVolumeImporter>
#include <kvs/RayCastingRenderer>

int main( int argc, char** argv )
{
    kvs::Application app( argc, argv );
    kvs::Screen screen( &app );
    screen.show();

    kvs::StructuredVolumeObject* volume = new kvs::StructuredVolumeImporter( argv[1] );

    kvs::TransferFunction tfunc( 256 )
    kvs::RayCastingRenderer* renderer = new kvs::RayCastingRenderer();
    renderer->setTransferFunction( tfunc );
    renderer->enableLODControl();

    screen.registerObject( volume, renderer );

    return app.run();
}
```

```
$ kvsmake -G
$ kvsmake
$ ./6.2 ~/Project/KVS.data/lobster.fld
```

### GPU高速化技術の利用
KVSでは、GPU高速化技術を利用して実装したレイキャスティングレンダラー（kvs::glsl::RayCastingRenderer）も提供しています。ヘッダファイルの追加は必要ありません。先ほど、設定したレンダラーを以下のように修正してください。このレンダラーには、詳細度制御機能がまだ実装されていないので、enableLODControlメソッドを、コメントアウトまたは削除しておいてください。

```c++
kvs::TransferFunction tfunc( 256 )
kvs::glsl::RayCastingRenderer* renderer = new kvs::glsl::RayCastingRenderer();
renderer->setTransferFunction( tfunc );
```

### 伝達関数エディタの利用
先のサンプルコードでは、伝達関数の指定は、コード内で直接指定していました。必要に応じて、addPointメソッドを使って、独自の色関数および不透明度関数を作成することで、いろいろな設定変更が可能となりますが、直接数値での設定は直感的ではなく、一般的には、困難な作業です。KVSでは、伝達関数を直感的に指定するためのユーザインターフェース（伝達関数エディタ）を提供しています。この伝達関数エディタを利用するためには、kvs::TransferFunctionEditorクラスを継承して、applyメソッド内に独自の処理を実装します。以下に、その例を示します。

```c++
#include <kvs/TransferFunctionEditor>

class MyEditor : public kvs::TransferFunctionEditor
{
public:
    MyEditor( kvs::Screen* screen ):
        kvs::TransferFunctionEditor( screen ){}

    void apply()
    {
        using Renderer = kvs::RayCastingRenderer;
        kvs::Scene* scene = kvs::Screen::DownCast( screen() )->scene();
        Renderer* renderer = Renderer::DownCast( scene->renderer() );
        renderer->setTransferFunction( transferFunction() );
        screen()->redraw();
    }
};
```

伝達関数クラスの定義ができれば、main関数内で以下のようにしてこのクラスを利用します。

```c++
MyEditor editor( &screen );
editor.setVolumeObject( volume );
editor.show();
```

プログラム全体を以下に示します。main.cppを修正し、プログラムの実行を確認してください。表示される伝達関数エディタ上で、カラーパレットから色を選択し、表示されているカラーマップ上でマウスをドラッグすると、該当領域のその選択した色を割り当てることができます。マウスをドラッグする位置（高さ方向）によって、既存カラーマップの色と混ざる色の割合が変化します。低い位置でドラッグした場合は薄く混ざり、高い位置でドラッグした場合濃く混ざります。不透明度マップもカラーマップと同様にマップ上をマウスでドラッグして不透明度を割り当てます。ドラッグする位置の高さが不透明度になります。変更した後は、Applyというボタンを押下すると、その設定が可視化結果に反映されます。

```c++
#include <kvs/Application>
#include <kvs/Screen>
#include <kvs/StructuredVolumeObject>
#include <kvs/StructuredVolumeImporter>
#include <kvs/RayCastingRenderer>
#include <kvs/TransferFunctionEditor>

class MyEditor : public kvs::TransferFunctionEditor
{
public:
    MyEditor( kvs::Screen* screen ):
        kvs::TransferFunctionEditor( screen ){}

    void apply()
    {
        using Renderer = kvs::RayCastingRenderer;
        kvs::Scene* scene = kvs::Screen::DownCast( screen() )->scene();
        Renderer* renderer = Renderer::DownCast( scene->renderer() );
        renderer->setTransferFunction( transferFunction() );
        screen()->redraw();
    }
};

int main( int argc, char** argv )
{
    kvs::Application app( argc, argv );
    kvs::Screen screen( &app );
    screen.show();

    kvs::StructuredVolumeObject* volume = new kvs::StructuredVolumeImporter( argv[1] );

    kvs::TransferFunction tfunc( 256 )
    kvs::RayCastingRenderer* renderer = new kvs::RayCastingRenderer();
    renderer->setTransferFunction( tfunc );
    renderer->enableLODControl();

    screen.registerObject( volume, renderer );

    MyEditor editor( &screen );
    editor.setVolumeObject( volume );
    editor.show();

    return app.run();
}
```

上の例では、kvs::TransferFunctionEditorクラスを継承して伝達関数を反映する方法を示しましたが、継承せずに関数オブジェクト（ラムダ式）を使って直接Apply機能を実装することができます。以下にその例を示します。

```c++
#include <kvs/Application>
#include <kvs/Screen>
#include <kvs/StructuredVolumeObject>
#include <kvs/StructuredVolumeImporter>
#include <kvs/RayCastingRenderer>
#include <kvs/TransferFunctionEditor>

int main( int argc, char** argv )
{
    kvs::Application app( argc, argv );
    kvs::Screen screen( &app );
    screen.show();

    kvs::StructuredVolumeObject* volume = new kvs::StructuredVolumeImporter( argv[1] );

    kvs::TransferFunction tfunc( 256 )
    kvs::RayCastingRenderer* renderer = new kvs::RayCastingRenderer();
    renderer->setTransferFunction( tfunc );
    renderer->enableLODControl();

    screen.registerObject( volume, renderer );

    kvs::TransferFunctionEditor editor( &screen );
    editor.setVolumeObject( volume );
    editor.apply( [&] ( kvs::TransferFunction tfunc )
    {
        renderer->setTransferFunction( tfunc );
        screen.redraw();
    } );
    editor.show();

    return app.run();
}
```

### シェーディング
両レンダラーともシェーディング手法およびそのパラメータを変更することができます。4.3でkvs::glsl::PolygonRendererに設定した時と同様の方法で設定することができます。以下に例を示します。

#### Lambertian shading
```c++
float ka = 0.4f;
float kd = 0.6f;
renderer->setShader( kvs::Shader::Lambert( ka, kd ) );
```

#### Phong shading
```c++
float ka = 0.3f;
float kd = 0.5f;
float ks = 0.8f;
float s = 100.0f;
renderer->setShader( kvs::Shader::Phong( ka, kd, ks, s ) );
```

#### Blinn-Phong shading
```c++
float ka = 0.3f;
float kd = 0.5f;
float ks = 0.8f;
float s = 100.0f;
renderer->setShader( kvs::Shader::Phong( ka, kd, ks, s ) );
```
