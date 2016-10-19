# 3. オブジェクト
KVSでは、描画の対象となるデータのことをオブジェクトと呼んでいます。オブジェクトは、幾何オブジェクトとボリュームオブジェクトに分類されます。幾何オブジェクトは、さらに、点オブジェクト、線分オブジェクト、面オブジェクトに分類されます。ボリュームオブジェクトは、空間中に離散的に分布する数値データとして表現されるデータです。主に、数値シミュレーション計算の結果として出力され、その形状の複雑さに応じて、構造格子型ボリュームオブジェクトと非構造型ボリュームオブジェクトに分類されます。ここでは各オブジェクトの扱い方について例を示しながら説明します。

まず、本演習問題用のディレクトリを作成します。Workディレクトリに移動し、その直下に「Prac3」という名前のディレクトリを作成した後、そこに移動してください。

```
$ cd ~/Work
$ mkdir Prac3
$ cd Prac3
```

## 3.1 点オブジェクト
点オブジェクト（ポイントオブジェクト）は、幾何形状を構成する最も基本的な描画要素です。数学的には、点は大きさ・面積・長さを持たない無限に小さい要素として定義されていますが、コンピュータグラフィックスにおいては、通常、ディスプレイで表示可能な最小単位（ピクセル）が有限であるため、点は有限の大きさを持ちます。

### データ構造
データ構造に関しては[ここ](https://github.com/naohisas/KVS/wiki/Point%20Object)に説明がありますので参考にしてください。

### サンプルコード
実際にサンプルコードを示しながら、点オブジェクトの構造を示します。Prac3ディレクトリの直下に「3.1」という名前のディレクトリを作成し、そこに移動してください。

```
$ mkdir 3.1
$ cd 3.1
```

点オブジェクトを作成し、そのデータを画面に表示するビューワプログラムを作成します。main.cppに以下の内容を記述してください。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/PointObject>

// 点の数
const size_t N = 4;

// 座標値配列の定義
kvs::Real32 CoordArray[ N * 3 ] = {
    1.0, 0.0, 2.0,  // 点0の座標 (1.0, 0.0, 2.0)
    2.0, 0.0, 2.0,  // 点1の座標 (2.0, 0.0, 2.0)
    1.5, 0.8, 1.7,  // 点2の座標 (1.5, 0.8, 1.7)
    1.5, 0.0, 1.1   // 点3の座標 (1.5, 0.0, 1.1)
};

// カラー値配列の定義
kvs::UInt8 ColorArray[ N * 3 ] = {
    255,   0,   0,  // 点0の色 赤(255,   0,   0)
      0, 255,   0,  // 点1の色 緑(  0, 255,   0)
      0,   0, 255,  // 点2の色 青(  0,   0, 255)
    255, 255,   0   // 点3の色 黄(255, 255,   0)
};

// 点オブジェクトを生成する関数
kvs::PointObject* CreatePointObject()
{
    // KVSの配列クラス（kvs::ValueArray）にセットする。
    kvs::ValueArray<kvs::Real32> coords( CoordArray, N * 3 );
    kvs::ValueArray<kvs::UInt8> colors( ColorArray, N * 3 );

    // 点オブジェクトを生成する。
    kvs::PointObject* object = new kvs::PointObject();
    object->setCoords( coords );
    object->setColors( colors );
    object->setSize( 10 );

    // 生成した点オブジェクトのポインタを返す。
    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // 点オブジェクトの生成
    kvs::PointObject* object = CreatePointObject();

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Point Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行し表示される点オブジェクトを確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./3.1
```

## 3.2 線分オブジェクト
線分オブジェクト（ラインオブジェクト）は、点を接続することによって表現することが可能なため、先に説明した点オブジェクトの情報に加え、点の接続情報を持ちます。

### データ構造
データ構造に関しては[ここ](https://github.com/naohisas/KVS/wiki/Line%20Object)に説明がありますので参考にしてください。

### サンプルコード
実際にサンプルコードを示しながら、線分オブジェクトの構造を示します。Prac3ディレクトリの直下に「3.2」という名前のディレクトリを作成し、そこに移動してください。

```
$ mkdir 3.2
$ cd 3.2
```

線分オブジェクトを作成し、そのデータを画面に表示するビューワプログラムを作成します。main.cppに以下の内容を記述してください。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/LineObject>

// 点の数
const size_t N = 4;

// 線分の数
const size_t L = 6;

// 座標値配列の定義
kvs::Real32 CoordArray[ N * 3 ] = {
    1.0, 0.0, 2.0,  // 点0の座標 (1.0, 0.0, 2.0)
    2.0, 0.0, 2.0,  // 点1の座標 (2.0, 0.0, 2.0)
    1.5, 0.8, 1.7,  // 点2の座標 (1.5, 0.8, 1.7)
    1.5, 0.0, 1.1   // 点3の座標 (1.5, 0.0, 1.1)
};

// カラー値配列の定義
kvs::UInt8 ColorArray[ N * 3 ] = {
    255,   0,   0,  // 点0の色 赤(255,   0,   0)
      0, 255,   0,  // 点1の色 緑(  0, 255,   0)
      0,   0, 255,  // 点2の色 青(  0,   0, 255)
    255, 255,   0   // 点3の色 黄(255, 255,   0)
};

// 接続情報配列の定義
kvs::UInt32 ConnectionArray[ L * 2 ] = {
    0, 1,  // 点0と点1を接続
    1, 2,  // 点1と点2を接続
    2, 0,  // 点2と点0を接続
    3, 0,  // 点3と点0を接続
    3, 1,  // 点3と点1を接続
    3, 2   // 点3と点2を接続
};

// 線分オブジェクトを生成する関数
kvs::LineObject* CreateLineObject()
{
    // KVSの配列クラス（kvs::ValueArray）にセットする。
    kvs::ValueArray<kvs::Real32> coords( CoordArray, N * 3 );
    kvs::ValueArray<kvs::UInt8> colors( ColorArray, N * 3 );
    kvs::ValueArray<kvs::UInt32> connections( ConnectionArray, L * 2 );

    // 線分オブジェクトを生成する。
    kvs::LineObject* object = new kvs::LineObject();
    object->setCoords( coords );
    object->setColors( colors );
    object->setConnections( connections );
    object->setSize( 10 );
    object->setLineType( kvs::LineObject::Segment );
    object->setColorType( kvs::LineObject::VertexColor );

    // 生成した線分オブジェクトのポインタを返す。
    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // 線分オブジェクトの生成
    kvs::LineObject* object = CreateLineObject();

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Line Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行し表示される線分オブジェクトを確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./3.2
```

## 3.3 面オブジェクト
面オブジェクト（ポリゴンオブジェクト）は、複数の稜線（エッジ）からなる平面上の多角形（ポリゴン）を組み合わせて表現されます。通常、ポリゴンオブジェクトを構成する多角形には、三角形や四角形が用いられます。

### データ構造
データ構造に関しては[ここ](https://github.com/naohisas/KVS/wiki/Polygon%20Object)に説明がありますので参考にしてください。

### サンプルコード
実際にサンプルコードを示しながら、面オブジェクトの構造を示します。Prac3ディレクトリの直下に「3.3」という名前のディレクトリを作成し、そこに移動してください。

```
$ mkdir 3.3
$ cd 3.3
```

面オブジェクトを作成し、そのデータを画面に表示するビューワプログラムを作成します。main.cppに以下の内容を記述してください。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/PolygonObject>

// 点の数
const size_t N = 4;

// ポリゴンの数
const size_t P = 4;

// 座標値配列の定義
kvs::Real32 CoordArray[ N * 3 ] = {
    1.0, 0.0, 2.0,  // 点0の座標 (1.0, 0.0, 2.0)
    2.0, 0.0, 2.0,  // 点1の座標 (2.0, 0.0, 2.0)
    1.5, 0.8, 1.7,  // 点2の座標 (1.5, 0.8, 1.7)
    1.5, 0.0, 1.1   // 点3の座標 (1.5, 0.0, 1.1)
};

// カラー値配列の定義
kvs::UInt8 ColorArray[ N * 3 ] = {
    255,   0,   0,  // 点0の色 赤(255,   0,   0)
      0, 255,   0,  // 点1の色 緑(  0, 255,   0)
      0,   0, 255,  // 点2の色 青(  0,   0, 255)
    255, 255,   0   // 点3の色 黄(255, 255,   0)
};

// 法線ベクトル配列の定義
kvs::Real32 NormalArray[ N * 3 ] = {
     0.00,  0.3,  0.8,  // 点0に対する法線ベクトル
     0.00, -0.9,  0.0,  // 点1に対する法線ベクトル
     0.72,  0.3, -0.4,  // 点2に対する法線ベクトル
    -0.72,  0.3, -0.4   // 点3に対する法線ベクトル
};

// 接続情報配列の定義
kvs::UInt32 ConnectionArray[ P * 3 ] = {
    0, 1, 2,  // 点0, 1, 2を接続
    0, 3, 1,  // 点0, 3, 1を接続
    1, 3, 2,  // 点0, 3, 2を接続
    0, 2, 3   // 点0, 2, 3を接続
};

// ポリゴンオブジェクトを生成する関数
kvs::PolygonObject* CreatePolygonObject()
{
    // KVSの配列クラス（kvs::ValueArray）にセットする。
    kvs::ValueArray<kvs::Real32> coords( CoordArray, N * 3 );
    kvs::ValueArray<kvs::UInt8> colors( ColorArray, N * 3 );
    kvs::ValueArray<kvs::Real32> normals( NormalArray, N * 3 );
    kvs::ValueArray<kvs::UInt32> connections( ConnectionArray, P * 3 );

    // ポリゴンオブジェクトを生成する。
    kvs::PolygonObject* object = new kvs::PolygonObject();
    object->setCoords( coords );
    object->setColors( colors );
    object->setNormals( normals );
    object->setConnections( connections );
    object->setPolygonType( kvs::PolygonObject::Triangle );
    object->setColorType( kvs::PolygonObject::VertexColor );
    object->setNormalType( kvs::PolygonObject::VertexNormal );

    // 生成したポリゴンオブジェクトのポインタを返す。
    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // ポリゴンオブジェクトの生成
    kvs::PolygonObject* object = CreatePolygonObject();

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Polygon Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行し表示される面オブジェクトを確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./3.3
```

## 3.4 構造格子型ボリュームオブジェクト
構造格子型ボリュームオブジェクトは、各辺が座標軸に平行な直方体またはそれを歪ませた形状として表現されます。また、隣接する格子間において、境界面を除く内部の節点を共有する格子の数は8であり、格子の稜線（エッジ）を共有する格子の数は4となります。

### データ構造
データ構造に関しては[ここ](https://github.com/naohisas/KVS/wiki/Structured%20Volume%20Object)に説明がありますので参考にしてください。

### サンプルコード
実際にサンプルコードを示しながら、構造格子型ボリュームオブジェクトの構造を示します。Prac3ディレクトリの直下に「3.4」という名前のディレクトリを作成し、そこに移動してください。

```
$ mkdir 3.4
$ cd 3.4
```

構造格子型ボリュームオブジェクトを作成し、そのデータを画面に表示するビューワプログラムを作成します。main.cppに以下の内容を記述してください。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/StructuredVolumeObject>
#include <kvs/ExternalFaces>

// 格子の解像度
const size_t dimx = 3;
const size_t dimy = 3;
const size_t dimz = 3;

// 数値データのベクトル長
const size_t veclen = 1;

// 数値データ
kvs::UInt8 ValueArray[ dimx * dimy * dimz * veclen ] = {
     0,  10,   0,
    50, 255, 200,
     0, 100,   0,

    50,   0, 150,
     0,   0,   0,
   150,   0,  50,

     0, 255, 0,
    50,  10, 50,
     0, 255, 0
};

// 構造格子型ボリュームオブジェクト（均一格子）を生成する関数
kvs::StructuredVolumeObject* CreateStructuredVolumeObject()
{
    // KVSの動的型配列クラス（kvs::AnyValueArray）にセットする。
    kvs::ValueArray<kvs::UInt8> values( ValueArray, sizeof( ValueArray ) );

    // 構造格子型ボリュームオブジェクトを生成する。
    kvs::StructuredVolumeObject* object = new kvs::StructuredVolumeObject();
    object->setGridType( kvs::StructuredVolumeObject::Uniform );
    object->setVeclen( veclen );
    object->setResolution( kvs::Vector3ui( dimx, dimy, dimz ) );
    object->setValues( kvs::AnyValueArray( values ) );

    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // 構造格子型ボリュームオブジェクト（均一格子）の生成
    kvs::StructuredVolumeObject* volume = CreateStructuredVolumeObject();

    // 境界面ポリゴンの抽出
    // ※ボリュームデータをいったんポリゴンデータに変換する。
    kvs::PolygonObject* object = new kvs::ExternalFaces( volume );

    // ボリュームデータの削除
    // ※ポリゴンデータに変換したため元データを削除する。
    delete volume;

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Structured Volume Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行し表示される構造格子型ボリュームオブジェクトを確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./3.4
```

## 3.5 非構造格子型ボリュームオブジェクト
非構造格子型ボリュームオブジェクトは、隣接する格子間の関係が規則的でなく、明示的な節点番号リストおよび節点の座標データの両方を持つ必要があります。多くの場合、節点番号のリストを使って格子を表現します。3次元空間を構成する格子の形状は任意であるため、対象となる3次元空間を格子分割する上での自由度が高い点が長所です。その代わり、格子形状の種類が多いという点で、構造格子型ボリュームオブジェクトよりも、格子内部の任意点における数値データ値の補間計算に時間がかかるという点が短所となります。

### データ構造
データ構造に関しては[ここ](https://github.com/naohisas/KVS/wiki/Unstructured%20Volume%20Object)に説明がありますので参考にしてください。

### サンプルコード
実際にサンプルコードを示しながら、非構造格子型ボリュームオブジェクトの構造を示します。Prac3ディレクトリの直下に「3.5」という名前のディレクトリを作成し、そこに移動してください。

```
$ mkdir 3.5
$ cd 3.5
```

非構造格子型ボリュームオブジェクトを作成し、そのデータを画面に表示するビューワプログラムを作成します。main.cppに以下の内容を記述してください。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/UnstructuredVolumeObject>
#include <kvs/ExternalFaces>

// 節点数と要素数
const size_t nnodes = 7;
const size_t ncells = 5;

// 数値データのベクトル長
const size_t veclen = 1;

// 座標値配列の定義
kvs::Real32 CoordArray[ nnodes * 3 ] = {
    0.0,  7.0,  7.0,  // 点0の座標
    5.0, 14.0,  7.0,  // 点1の座標
    9.0,  7.0,  7.0,  // 点2の座標
    4.0,  9.0, 14.0,  // 点3の座標
    4.0,  9.0,  0.0,  // 点4の座標
    5.0,  4.0,  4.0,  // 点5の座標
    4.0,  0.0,  9.0   // 点6の座標
};

// 数値データ
kvs::Real32 ValueArray[ nnodes * veclen ] = {
    0.8, // 点0の数値データ
    0.3, // 点1の数値データ
    0.4, // 点2の数値データ
    0.4, // 点3の数値データ
    0.2, // 点4の数値データ
    0.5, // 点5の数値データ
    0.3  // 点6の数値データ
};

// 接続情報配列の定義
kvs::UInt32 ConnectionArray[ ncells * 4 ] = {
    0, 1, 2, 3, // 点0, 1, 2, 3を接続（四面体0）
    0, 1, 2, 4, // 点0, 1, 2, 4を接続（四面体1）
    0, 2, 4, 5, // 点0, 2, 4, 5を接続（四面体2）
    0, 2, 5, 6, // 点0, 2, 5, 6を接続（四面体3）
    0, 2, 3, 6  // 点0, 2, 3, 6を接続（四面体4）
};

// 非構造格子型ボリュームオブジェクト（四面体１次要素）を生成する関数
kvs::UnstructuredVolumeObject* CreateUnstructuredVolumeObject()
{
    // KVSの配列クラス（kvs::ValueArray）および動的型配列クラス（kvs::AnyValueArray）にセットする。
    kvs::ValueArray<kvs::Real32> coords( CoordArray, sizeof( CoordArray ) / sizeof( kvs::Real32)  );
    kvs::ValueArray<kvs::UInt32> connections( ConnectionArray, sizeof( ConnectionArray ) / sizeof( kvs::UInt32) );
    kvs::ValueArray<kvs::Real32> values( ValueArray, sizeof( ValueArray ) / sizeof( kvs::Real32) );

    // 非構造格子型ボリュームオブジェクトを生成する。
    kvs::UnstructuredVolumeObject* object = new kvs::UnstructuredVolumeObject();
    object->setCellType( kvs::UnstructuredVolumeObject::Tetrahedra );
    object->setVeclen( veclen );
    object->setNumberOfNodes( nnodes );
    object->setNumberOfCells( ncells );
    object->setCoords( coords );
    object->setConnections( connections );
    object->setValues( values );

    return object;
}

// メイン関数
int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );

    // 非構造格子型ボリュームオブジェクト（四面体１次要素）の生成
    kvs::UnstructuredVolumeObject* volume = CreateUnstructuredVolumeObject();

    // 境界面ポリゴンの抽出
    // ※ボリュームデータをいったんポリゴンデータに変換する。
    kvs::PolygonObject* object = new kvs::ExternalFaces( volume );

    // ボリュームデータの削除
    // ※ポリゴンデータに変換したため元データを削除する。
    delete volume;

    kvs::glut::Screen screen( &app );
    screen.setTitle( "Unstructured Volume Object" );
    screen.registerObject( object );
    screen.show();

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行し表示される非構造格子型ボリュームオブジェクトを確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./3.5
```
