# 5. 画像データの可視化
KVSを使って画像データを表示する方法について説明します。画像データは、3で説明したオブジェクトの分類には含まれていませんでしたが、KVSでは、画像データもオブジェクトの一つ（イメージオブジェクト）として、作成または画像ファイルから読み込むことができます。ここでは、簡単な画像表示アプリケーションを作成します。

まず、本演習問題用のディレクトリを作成します。Workディレクトリに移動し、その直下に「Ex5」という名前のディレクトリを作成した後、そこに移動してください。

```
$ cd ~/Work
$ mkdir Ex5
$ cd Ex5
```

## 5.1 画像データ
KVSでは、対応するフォーマットで記述された画像データを直接読み込むことができますが、ここでは、簡単な画像データをプログラム中で作成しながらそのデータ構造について説明します。Ex5ディレクトリの直下に「5.1」という名前のディレクトリを作成し、そこに移動してください。

```
$ cd ~/Work/Ex5
$ mkdir 5.1
$ cd 5.1
```

以下の内容で「main.cpp」という名前のファイルを作成してください。ファイルの先頭には、画像データを扱うためのクラスのヘッダファイル（```<kvs/ColorImage>```）をインクルードしておいてください。

```c++
#include <kvs/ColorImage>

int main()
{
    return 0;
}
```

### 画像データの作成

まず、画像データを扱うためのクラス（kvs::ColorImage）を定義します。作成する画像のサイズは、512x512とします。

```c++
size_t width = 512;
size_t height = 512;
kvs::ColorImage image( width, height );
```

作成した画像データの各画素に色を割り当てます。色は、kvs::RGBColorクラスを使って指定することができます。kvs::RGBColorクラスは、赤（R）、緑（G）、青（B）の3つの成分から構成され、各成分は8ビットの符号なし整数値で表現されます。例えば、赤成分は0〜255までの256階調の整数値で表現され、その他2つの成分についても同様に表現された場合、全部で約1677万通り(256x256x256)の色を表現することができます。以下にいくつかの色の数値を示します。

```c++
kvs::RGBColor black( 0, 0, 0 );
kvs::RGBColor white( 255, 255, 255 );
kvs::RGBColor gray( 128, 128, 128 );
kvs::RGBColor red( 255, 0, 0 );
kvs::RGBColor green( 0, 255, 0 );
kvs::RGBColor blue( 0, 0, 255 );
kvs::RGBColor yellow( 255, 255, 0 );
kvs::RGBColor cyan( 0, 255, 255 );
kvs::RGBColor magenta( 255, 0, 255 );
```

では、実際に画像データに対して色を割り当てます。kvs::ColorImageクラスでは、指定される画素(i,j)に対して色を割り当てるためのメソッド（setPixel）が定義されています。以下では、すべての画素に対して、青色を割り当てる例を示します。

```c++
kvs::RGBColor blue( 0, 0, 255 );
for ( size_t j = 0; j < height; i++ )
{
    for ( size_t i = 0; i < width; i++ )
    {
        image.setPixel( i, j, blue );
    }
}
```

すべての画素値を設定した画像をファイルに出力し、その内容を確認します。先のmain.cppを以下のように修正し、保存してください。

```c++
#include <kvs/ColorImage>
#include <kvs/RGBColor>

int main()
{
    size_t width = 512;
    size_t height = 512;
    kvs::ColorImage image( width, height );

    kvs::RGBColor blue( 0, 0, 255 );
    for ( size_t j = 0; j < height; i++ )
    {
        for ( size_t i = 0; i < width; i++ )
        {
            image.setPixel( i, j, blue );
        }
    }

    image.write( "blue.bmp" );

    return 0;
}
```

保存が出来れば、以下の手順でコンパイルした後、出力された画像（blue.bmp）を開いて確認してください。Macであればターミナルからopenコマンドを使って画像を表示することができます。

```
$ kvsmake -G
$ kvsmake
$ ./5.1
$ open blue.bmp
```

続いて、可視化アプリケーションなどでよく利用されるレインボーカラーマップ画像を作成します。レインボーカラーマップの作成方法には、様々なものがありますが、ここでは、HSV色空間を利用して作成します。HSV色空間とは、色相(H)、彩度(S)、明度(V)の3つの成分で表現される色空間のことです。色相は色の種類を表し、0〜360°の範囲で表現されます。そして、彩度は色の鮮やかさ、明度は色の明るさを表し、それぞれ、0〜100%の範囲で表現されます。KVSでは、HSV色空間を表すためのクラスを提供しています。以下では、その利用例を示します。

```c++
float h = 1.0f; // 0〜1に正規化された値を指定
float s = 1.0f; // 0〜1に正規化された値を指定
float v = 1.0f; // 0〜1に正規化された値を指定
kvs::HSVColor color( h, s, v );
```

また、以下のように、kvs::HSVColorクラスとkvs::RGBColorクラスを使って、相互に色空間を変換することができます。

```c++
kvs::HSVColor hsv( 1.0f, 1.0f, 1.0f );
kvs::RGBColor rgb( hsv );
```

```c++
kvs::RGBColor rgb( 255, 255, 255 );
kvs::HSVColor hsv( rgb );
```

さて、レインボーカラーマップ画像を作成します。HSV色空間で、彩度と明度を100%に固定して、色相を240°から0°に逆回転して得られるRGB値を並べると、青から緑そして赤へ変化するレインボーカラーマップ画像を作成することができます。ここでは、作成する画像の左端から右端にかけて、青から赤に変化する画像を作成します。先に作成したmain.cppを以下のように修正して、ソースコードを再コンパイルしてプログラムを実行してください。そして、出力される画像（rainbow.bmp）を確認してください。

```c++
#include <kvs/ColorImage>
#include <kvs/RGBColor>
#include <kvs/HSVColor>

int main()
{
    size_t width = 512;
    size_t height = 512;
    kvs::ColorImage image( width, height );

    float min_hue = 0.0f;
    float max_hue = 240.0f;
    float increment = ( max_hue - min_hue ) / ( width - 1 );
    for ( size_t j = 0; j < height; i++ )
    {
        for ( size_t i = 0; i < width; i++ )
        {
            float h = ( max_hue - increment * i ) / 360.0f;
            kvs::HSVColor hsv( h, 1.0f, 1.0f );
            kvs::RGBColor rgb( hsv );
            image.setPixel( i, j, rgb );
        }
    }

    image.write( "rainbow.bmp" );

    return 0;
}
```

```
$ kvsmake -G
$ kvsmake
$ ./5.1
```

### 画像データの読み込み
KVSが対応するフォーマットで記述された画像データの場合は、kvs::ColorImageクラスを使って簡単に読み込むことができます。以下では、先ほど出力した画像(rainbow.bmp)を読み込む例を示します。

```c++
kvs::ColorImage image( "rainbow.bmp" );
```

または

```c++
kvs::ColorImage image;
bool stat = image.read( "rainbow.bmp" );
if ( !stat ) { std::cout << "failure" << std::endl; }
```

## 5.2 画像データの表示
KVSを使って作成したまたは読み込んだ画像データを表示する方法について説明します。Ex5ディレクトリの直下に「5.2」という名前のディレクトリを作成し、そこに移動してください。

```
$ cd ~/Work/Ex5
$ mkdir 5.2
$ cd 5.2
```

以下の内容で「main.cpp」という名前のファイルを作成してください。

```c++
int main()
{
    return 0;
}
```

### 画像オブジェクト
KVSを使って画像データを表示するためには、対象となるデータを画像オブジェクト（kvs::ImageObject）に変換する必要があります。ここでは、先ほどの扱ったkvs::ColorImageからkvs::ImageObjectへ変換する方法を説明します。まず、kvs::ImageObjectを使うためのヘッダファイルをインクルードします。

```c++
#include <kvs/ImageObject>
```

先ほど出力した画像データ（rainbow.bmp）を読み込み、kvs::ImageObjectへ変換する例を以下に示します。ただし、ここでは5.1でrainbow.bmpが出力されていることを前提としています。

```c++
kvs::ColorImage image( "../5.1/rainbow.bmp" );
kvs::ImageObject* object = new kvs::ImageObject( image.width(), image.height(), image.pixels() );
```

上の```image.pixels()```は、kvs::ColorImageクラスで読み込んだ画像の画素値配列データ（kvs::ValueArray<unsigned char>）を表しています。この配列データは、すべての画素値がR,G,B,R,G,B,R,G,B,...という順で連続して並んだ1次元配列データです。

KVSでは、画像オブジェクト読み込みクラス（kvs::ImageImporter）を使って、kvs::ColorImageを使わずに、直接画像オブジェクトを生成することができます。対応するヘッダファイルをインクルードし、以下のようにして画像データを読み込むことも可能です。

```c++
#include <kvs/ImageImporter>
```

```c++
kvs::ImageObject* object = new kvs::ImageImporter( "rainbow.bmp" );
```

### 画像レンダラー
KVSでは、画像オブジェクト（kvs::ImageObject）は、画像レンダラー(kvs::ImageRenderer)を使って表示されます。対応するヘッダファイルをインクルードします。

```c++
#include <kvs/ImageRenderer>
```

画像表示プログラムの作成には、前の章で説明したkvs::glut::Applicationクラスとkvs::glut::Screenクラスを利用します。main.cppを以下のように修正してください。

```c++
#include <kvs/glut/Application>
#include <kvs/glut/Screen>
#include <kvs/ImageObject>
#include <kvs/ImageRenderer>
#include <kvs/ImageImporter>

int main( int argc, char** argv )
{
    kvs::glut::Application app( argc, argv );
    kvs::glut::Screen screen( &app );
    screen.show();

    kvs::ImageObject* object = new kvs::ImageImporter( "../5.1/rainbow.bmp" );
    kvs::ImageRenderer* renderer = new kvs::ImageRenderer();
    screen.registerObject( object, renderer );

    return app.run();
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行し レンボーカラーマップ画像が表示されることを確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./5.2
```
