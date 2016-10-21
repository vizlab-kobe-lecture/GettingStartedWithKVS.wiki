# 2. 配列データ
一般的なプログラミングにおいて、同一の型のデータ値を複数連続して格納するために配列を利用します。可視化プログラミングでも、座標値や数値データは配列として表現されています。通常の配列データを扱った場合、特に、動的にメモリを確保した場合に必要となるメモリ解放処理などの管理が複雑になることが多く、ソフトウェアの動作に大きく影響します。KVSでは、配列データのメモリ管理を自動化し、メモリの解放忘れなどを防ぎ安全なプログラミングを行うために２つの数値配列クラスを提供しています。ここではこれらのクラスの扱い方について例を示しながら説明します。

まず、本演習問題用のディレクトリを作成します。Workディレクトリに移動し、その直下に「Ex2」という名前のディレクトリを作成した後、そこに移動してください。

```
$ cd ~/Work
$ mkdir Ex2
$ cd Ex2
```

## 2.1 数値配列クラス
KVSで、もっともよく利用する数値配列クラスについて説明します。Ex2ディレクトリの直下に「2.1」という名前のディレクトリを作成し、そこに移動してください。

```
$ mkdir 2.1
$ cd 2.1
```

まず、ソースコードファイルを作成します。以下の内容で「main.cpp」という名前のファイルを作成してください。

```c++
int main()
{
    return 0;
}
```

数値配列クラス（kvs::ValueArray<T>）を利用するために、main.cppの先頭に以下のコードを追加してください。

```c++
#include <kvs/ValueArray>
```

#### 定義
まずは、数値配列クラスの定義から確認します。ここでは、例として、要素数が3のfloat型の配列を定義します。kvs::ValueArrayクラスのコンストラクタに要素数を指定して、以下のようにして定義することができます。

```c++
kvs::ValueArray<float> a( 3 );
```

C言語では「```float a[3];```」というような記述で、配列を定義したのと同じことになります。次に、3つの要素に対して、数値を設定します。通常の配列と同じように[]を使って各要素にアクセスして、値を代入することができます。

```c++
kvs::ValueArray<float> a( 3 );
a[0] = 1.0f;
a[1] = 2.0f;
a[2] = 3.0f;
```

配列を使って、定義時に数値データを設定することも可能です。以下のようにして、コンストラクタの第1引数に配列の先頭ポインタ、第2引数に配列の要素数を指定して定義します。

```c++
float v[3] = { 1.0f, 2,0f, 3.0f };
kvs::ValueArray<float> a( v, 3 );
```

その他、C++の標準テンプレートライブラリに含まれるstd::vectorクラスを使って、数値データ（初期値）を設定することも可能です。以下のように、コンストラクタにstd::vector変数のみを指定します。ただし、std::vectorクラスを利用するためには、ヘッダファイル <vector> をインクルードする必要があります（```#include <vector>```）。

```c++
std::vector<float> v;
v.push_back( 1.0f );
v.push_back( 2.0f );
v.push_back( 3.0f );
kvs::ValueArray<float> a( v );
```

それでは、設定した配列データの内容をターミナルに表示するプログラムを作成し、動作を確認します。main.cppに以下の内容を記述してください。

```c++
#include <iostream>
#include <kvs/ValueArray>

int main()
{
    size_t size = 3;
    kvs::ValueArray<float> a( size );
    a[0] = 1.0f;
    a[1] = 2.0f;
    a[2] = 3.0f;

    for ( size_t i = 0; i < size; i++ )
    {
        std::cout << "a[" << i << "] = " << a[i] << std::endl;
    }

    return 0;
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行しターミナルに表示される内容を確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./2.1
```

#### メソッド
ここでは、数値配列クラスの主なメソッドの利用例を示します。

* 要素数：size
```c++
kvs::ValueArray<float> a( 3 );
size_t s = a.size(); // 3
```

* バイト数：byteSize
```c++
kvs::ValueArray<float> a( 3 );
size_t s = a.byteSize(); // sizeof(float) * 3 = 4 * 3 = 12バイト
```

* 先頭ポインタ：data
```c++
kvs::ValueArray<float> a( 3 );
float* p = a.data(); // データを格納している領域の先頭ポインタ
```

#### データのコピー
数値配列クラスでは、浅いコピー（shallow copy）と深いコピー（deep copy）の為のメソッドを提供しています。一般的に、配列データのコピー処理では、一方のデータを他方に複製し、結果として同じ数値を持つ2つの配列データが生成されます。浅いコピーでは、コード上、同じ数値を持つ2つの配列データが生成されますが、内部でデータを共有します。そのため、必要なデータ領域は、1つの配列データ分だけとなります。一方、深いコピーでは、実際にデータを別領域にコピーするために、2つ分の配列データ領域が必要となります。コピーのコストについても、浅いコピーではデータ領域の先頭ポインタを共有するだけであるためデータサイズに関係なくほとんど処理時間なくコピーされるのに対して、深いコピーではデータ領域の確保と実際のコピー処理が必要となるため、データサイズに応じた処理時間が発生します。ここでは、これら2つのコピーの例を示します。

* 浅いコピー（shallow copy）
```c++
kvs::ValueArray<float> a( 3 );
a[0] = 1.0f;
a[1] = 2.0f;
a[2] = 3.0f;

kvs::ValueArray<float> b = a; // shallow copy
std::cout << "b[0] = " << b[0] << std::endl; // 1.0

a[0] = 0.0f;
std::cout << "b[0] = " << b[0] << std::endl; // ???
```

* 深いコピー（deep copy）
```c++
kvs::ValueArray<float> a( 3 );
a[0] = 1.0f;
a[1] = 2.0f;
a[2] = 3.0f;

kvs::ValueArray<float> b = a.clone(); // deep copy
std::cout << "b[0] = " << b[0] << std::endl; // 1.0

a[0] = 0.0f;
std::cout << "b[0] = " << b[0] << std::endl; // ???
```

## 2.2 任意型数値配列クラス
変数を定義した時点で、型情報が不確定であった場合に利用する任意型数値配列クラスについて説明します。Ex2ディレクトリの直下に「2.2」という名前のディレクトリを作成し、そこに移動してください。

```
$ cd ~/Work/Ex2
$ mkdir 2.2
$ cd 2.2
```

まず、ソースコードファイルを作成します。以下の内容で「main.cpp」という名前のファイルを作成してください。

```c++
int main()
{
    return 0;
}
```

数値配列クラス（kvs::AnyValueArray）を利用するために、main.cppの先頭に以下のコードを追加してください。

```c++
#include <kvs/AnyValueArray>
```

#### 定義
任意型数値配列クラスを使って、型が不明なデータを格納するための変数を定義することができ、変数定義後に任意の型の配列データを設定することができます。

```c++
kvs::AnyValueArray a;
```

実際に数値データを設定する場合は、kvs::ValueArrayクラスを利用します。ここでは、要素数が3のfloat型の配列を使って任意型数値配列クラスを定義する例を示します。

```c++
kvs::ValueArray<float> a( 3 );
a[0] = 1.0f;
a[1] = 2.0f;
a[2] = 3.0f;

kvs::AnyValueArray b( a ); // shallow copy
```

型の異なる別の配列データを格納することも可能です。上のサンプルコードに以下のコードを追加します。

```c++
kvs::ValueArray<int> c( 3 );
c[0] = 4;
c[1] = 5;
c[2] = 6;

b = kvs::AnyValueArray( c ); // shallow copy
```

それでは、設定した配列データの内容をターミナルに表示するプログラムを作成し、動作を確認します。main.cppに以下の内容を記述してください。

```c++
#include <iostream>
#include <kvs/ValueArray>
#include <kvs/AnyValueArray>

int main()
{
    size_t size = 3;
    kvs::ValueArray<float> a( size );
    a[0] = 1.0f;
    a[1] = 2.0f;
    a[2] = 3.0f;

    for ( size_t i = 0; i < size; i++ )
    {
        std::cout << "a[" << i << "] = " << a[i] << std::endl;
    }

    kvs::AnyValueArray b( a ); // shallow copy

    for ( size_t i = 0; i < size; i++ )
    {
        std::cout << "b[" << i << "] = " << b.at<float>(i) << std::endl;
    }

    kvs::ValueArray<int> c( size );
    c[0] = 4;
    c[1] = 5;
    c[2] = 6;

    b = kvs::AnyValueArray( c ); // shallow copy

    for ( size_t i = 0; i < size; i++ )
    {
        std::cout << "b[" << i << "] = " << b.at<float>(i) << std::endl;
    }

    return 0;
}
```

保存が出来れば、以下の手順でコンパイルした後、プログラムを実行しターミナルに表示される内容を確認してください。

```
$ kvsmake -G
$ kvsmake
$ ./2.2
```

#### メソッド
ここでは、任意型数値配列クラスの主なメソッドの利用例を示します。ただし、以下の数値配列データvがすでに定義されているとする。
```c++
kvs::ValueArray<float> v( 3 );
v[0] = 1.0f;
v[1] = 2.0f;
v[2] = 3.0f;
```

* 要素数：size
```c++
kvs::AnyValueArray a( v );
size_t s = a.size(); // 3
```

* バイト数：byteSize
```c++
kvs::AnyValueArray a( v );
size_t s = a.byteSize(); // = v.byteSize()
```

* 先頭ポインタ：data
```c++
kvs::AnyValueArray a( v );
void* p = a.data();
```

* 型判定：typeID
```c++
kvs::AnyValueArray a( v );
kvs::Type::TypeID type = a.typeID();
switch ( type )
{
case kvs::Type::TypeInt8: { std::cout << "char" << std::endl; break; }
case kvs::Type::TypeUInt8: { std::cout << "unsigned char" << std::endl; break; }
case kvs::Type::TypeInt16: { std::cout << "short" << std::endl; break; }
case kvs::Type::TypeUInt16: { std::cout << "unsigned short" << std::endl; break; }
case kvs::Type::TypeInt32: { std::cout << "int" << std::endl; break; }
case kvs::Type::TypeUInt32: { std::cout << "unsigned int" << std::endl; break; }
case kvs::Type::TypeReal32: { std::cout << "float" << std::endl; break; }
case kvs::Type::TypeReal64: { std::cout << "double" << std::endl; break; }
default: { std::cout << "unknown" << std::endl; break; }
}
```

* 数値配列：asValueArray
```c++
kvs::AnyValueArray a( v );
kvs::Type::TypeID type = a.typeID();
if ( type == kvs::Type::TypeReal32 )
{
    kvs::ValueArray<float> b = a.asValueArray<float>();
}
```

* 要素データ：at
```c++
kvs::AnyValueArray a( v );
for ( size_t i = 0; i < a.size(); i++ )
{
    std::cout << "a[" << i << "] = " << a.at<int>(i) << std::endl; // i番目の要素がintにキャストされて返される。
}
```

#### データのコピー
任意型数値配列クラスも浅いコピーと深いコピーが可能であり、その方法はkvs::ValueArrayと同じです。以下に例を示します。

* 浅いコピー（shallow copy）
```c++
kvs::ValueArray<float> a( 3 );
a[0] = 1.0f;
a[1] = 2.0f;
a[2] = 3.0f;
kvs::AnyValueArray b( a ); // shallow copy

kvs::AnyValueArray c = b; // shallow copy
std::cout << "c[0] = " << c.at<float>(0) << std::endl; // 1.0

a[0] = 0.0f;
std::cout << "c[0] = " << c.at<float>(0) << std::endl; // ???
```

* 深いコピー（deep copy）
```c++
kvs::ValueArray<float> a( 3 );
a[0] = 1.0f;
a[1] = 2.0f;
a[2] = 3.0f;
kvs::AnyValueArray b( a ); // shallow copy

kvs::AnyValueArray c = b.clone(); // deep copy
std::cout << "c[0] = " << c.at<float>(0) << std::endl; // 1.0

a[0] = 0.0f;
std::cout << "c[0] = " << c.at<float>(0) << std::endl; // ???
```
