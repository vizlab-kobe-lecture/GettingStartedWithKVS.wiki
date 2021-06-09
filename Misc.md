# 7. その他
ここでは、プログラムを開発する中で、知っておくと便利ないくつかのサポートクラスを紹介します。

## 7.1 処理時間の計測
プログラムの性能を評価するときには、実行している処理の時間を計測する必要があります。KVSでは、処理時間を計測するためのタイマークラスkvs::Timerを提供しています。

```c++
#include <kvs/Timer>
```

以下のようにしてタイマー変数を定義します。

```c++
kvs::Timer timer;
```

そして、時間を計測したい処理の直前でstartメソッドを呼び出し、処理直後にstopメソッドを呼び出します。

```c++
timer.start();
// do something
timer.stop();
```

または、以下のようにして、定義と同時に計測を開始することもできます。

```c++
kvs::Timer timer( kvs::Timer::Start );
// do something
timer.stop();
```

計測した時間を取得する場合は、secメソッド（秒単位での取得）、msecメソッド（ミリ秒単位での取得）、または、usecメソッド（マイクロ秒単位での取得）を使います。また、可視化プログラムを作成する際に、レンダリング速度を計測する場合には、fpsメソッドを利用します。

```c++
float sec = timer.sec();
std::cout << "Processing time: " << sec << " [sec]" << std::endl;
```

## 7.2 計算関数
最大値や最小値などを計算する簡単な計算関数をいくつか紹介します。これらの関数を利用するためには、以下のヘッダファイルをインクルードします。

```c++
#include <kvs/Math>
```

### kvs::Math::Min
引数で指定される数値の中から最小の値を返す。
```c++
float a = 2.0f;
float b = 5.0f;
float c = 1.0f;
float d = 0.0f;
float x = kvs::Math::Min( a, b ); // 2.0
float y = kvs::Math::Min( a, b, c ); // 1.0
float z = kvs::Math::Min( a, b, c, d ); // 0.0
```

### kvs::Math::Max
引数で指定される数値の中から最大の値を返す。
```c++
float a = 2.0f;
float b = 1.0f;
float c = 4.0f;
float d = 6.0f;
float x = kvs::Math::Max( a, b ); // 2.0
float y = kvs::Math::Max( a, b, c ); // 4.0
float z = kvs::Math::Max( a, b, c, d ); // 6.0
```

### kvs::Math::Mix
指定される割合で線形補間された値を返す。
```c++
float x = 1.0f;
float y = 4.0f;
float a = 0.2f;
float z = kvs::Math::Mix( x, y, a ); // x * ( 1 - a ) + y * a
```

### kvs::Math::Clamp
指定される範囲に収められた値を返す。
```c++
float a = 3.0f;
float low = 1.0f;
float hight = 5.0f;
float x = kvs::Math::Clamp( a, low, high ); // 3.0
float y = kvs::Math::Clamp( a, 1.0f, 2.0f ); // 2.0
float z = kvs::Math::Clamp( a, 4.0f, 5.0f ); // 4.0
```

## 7.3 コマンドライン引数
コマンドラインプログラムを作成する場合、実行時に引数を指定して、その値をプログラム中で取得することができます。通常、C言語プログラムでは、main関数の引数に、「````int argc, char** argv```」という2つの変数を指定することで、プログラム実行時の指定引数を取得します。KVSでは、これらの変数で指定されるオプション指定などを簡単に扱うためのkvs::CommandLineクラスを提供しています。

```c++
#include <kvs/CommandLine>
```

以下のようにコマンドライン引数を処理するための変数を定義します。

```
kvs::CommandLine commandline( argc, argv );
```

まず、引数の仕様を定義します。ここでは、例えば、以下のようにプログラムが実行されることを想定します。ただし、オプションaは必須オプション、オプションbは未指定の場合1.0、file.txtは入力ファイル名（必須）とします。

```
$ ./Test -a 1.0 -b 2.0 file.txt
```

引数の仕様の定義には、addOptionメソッドとaddValueメソッドを利用します。addOptionメソッドは、第1引数にオプションの名前、第2引数にオプションの説明文、第3引数にオプションで指定する変数の数、第4引数に必須かどうかのフラグを指定します。addValueメソッドは、第1引数に指定する変数の説明、第2引数に必須かどうかのフラグを指定します。

```c++
commandline.addOption( "a","value 1 (required).", 1, true );
commandline.addOption( "b","value 2 (default: 1.0).", 1, false );
commandline.addValue( "filename.", true );
```

また、addHelpOtionメソッドを指定すると。実行時のコマンドライン引数に「-h」を指定すると、自動的にヘルプメッセージを生成し表示します。

```c++
commandline.addHelpOtion();
```

仕様の設定が完了すれば、parseメソッドを利用して、実際に指定された引数をチェックすることができます。parseメソッドは、設定した仕様を満たしていない場合に、falseを返します。

```c++
if ( !commandline.parse() ) { std::cerr << "Error" << std::endl; }
```

引数チェックをクリアした後は、指定された引数の値を取得します。オプションで指定される数値を取得するために、optionValueメソッドを使います。このメソッドはテンプレートメソッドになっているので、コマンドラインオプションで指定された値の型をここで指定します。そして、メソッドの引数にオプション名を指定します。

```c++
float a = commandline.optionValue<float>("a");
```

必須でないオプションについては、事前にオプションが指定されているかどうか確認をする必要があります。この確認には、hasOptionメソッドを利用します。

```c++
float b = 1.0f;
if ( commandline.hasOption("b") ) { b = commandline.optionValue<float>("o"); }
```

オプション名を指定しないで指定される引数を取得するためには、valueメソッドを利用します。これもテンプレートメソッドになっているので、引数の型を指定して使います。ここでは、ファイル名が指定されているものとして処理します。

```c++
std::string filename = commandline.value<std::string>();
```