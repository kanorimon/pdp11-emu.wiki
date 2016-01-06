# 逆アセンブラ
後で書きます

# 機械語インタプリタ（ユーザモードのバイナリシミュレータ）
## 準備
## 実装時に気を付ける命令
* DIV
* 


# エミュレータ
## 準備
### 命令の実行ごとにログを出力できるようにする
出力する情報
* R0～R5,SP,PC
* PSW
* 機械語
* 逆アセンブル結果（可能であれば）

出力例
> R0     R1     R2     R3     R4     R5     SP     PSW    PRI PRE-MODE NOW-MODE  ZNCV PC     INST   DISASM
> 044502 141642 140126 030000 074426 141616 141604 030300 0   3        6         ---- 002666:000207 rts pc

8進数で出力できるようにすると、simhをstep実行した場合の結果と簡単に突き合わせることができる。

### メソッドの呼び出しを出力できるようにする
出力する情報
* メソッド呼び出し時点までに呼ばれたメソッド名

出力例
> start_sleep_swtch_trap_trap1_exec_namei_bread_getblk_notavai_spl6

nmでメソッドに対応するアドレスが取得できるので、アドレスにアクセスした時に、その時点までのメソッド呼び出しを順番に出力する。
なお、simhで作成済みのv6rootに含まれるrkunixと、v6srcに含まれるrkunixはメソッドのアドレスが異なるので注意すること。

実装例としては、メソッド呼び出しごとにスタックにpushしておき、rtsが呼ばれたらpopすることが考えられる。
この場合、csv,swtch,exit,sleep,trap等、rtsされメソッド呼び出しはpushしない等の考慮をしても良い。

### (必要に応じて)現在のプロセスのアドレスを出力できるようにする
出力する情報
* u_procp

カーネルモードの$140000は実行中のuser構造体を指しているので、$140074にカーネルモードでアクセスすることで、現在のu_procp（user構造体に対応したproc[]エントリを指す）を出力できる。
プロセス切り替えを確認する場合に有用。
また、user構造体からproc[]エントリを参照することで、proc構造体の情報を得ることもできるので、$140000にアクセスすることはデバッグ上有効な手段。

## ハックの順番
1. 物理メモリ

ディスク（RK11）の実装前に、v6srcに含まれるrkunixを機械語インタプリタで読み込み、メモリ周辺をエミュレートできるようにしておく。
物理メモリは、0～0756666までの配列を用意する。
0760000以降は、後述するメモリマップドIOによって周辺デバイスのIOに割り当てられているので、メモリとしては使用しない。

2．MMU,PSW

MMUを実装して、仮想アドレスを
この時点では、MTPI/MFPIの命令が実装されていないはずなので、同時に実装する。

3. メモリマップドIO

770000以降のアドレスに対して、周辺デバイスIOをマッピングする。

4. 割り込み・トラップ

trapが発生した場合の処理を実装する。
* PCとPSWをスタックに積む
* トラップベクタが指すアドレスの値をPCに設定する
* トラップベクタが指すアドレス+2の値をPSWに設定する

5. キャラクタIOデバイス（KL11）


6. ブロックデバイス（RK11）

ディスクを実装する。




7. ブロックデバイス（TM11）

テープ装置を実装する。


## MMU
### カーネル空間とユーザ空間

* MTPI/MFPI

### 

## PSW
### PSW

* はじめてのOSソースコードリーディング(P)

> mov $170000,PSW

とした場合、以前のPSWが何であっても、$170000で上書きする。
従って、ZNCVのフラグも同時に全てOFFになる。

## 割り込み・トラップ
### 割り込みベクタ・トラップベクタ
* はじめてのOSソースコードリーディング(P)


## キャラクタIOデバイス(KL11)
### 仕様
* はじめてのOSソースコードリーディング(P)
* PDP-11 Peripherals Handbook(P)



## ブロックデバイス(RK11)
### 仕様
* はじめてのOSソースコードリーディング(P)
* PDP-11 Peripherals Handbook(P)

### BOOTROM


### ブートストラッププログラム


## ブロックデバイス(TM11)
### 仕様
* PDP-11 Peripherals Handbook(P)



# 参考文献
## PDP-11
* [PDP-11 Processor Handbook](https://pdos.csail.mit.edu/6.828/2005/readings/pdp11-40.pdf)
* [マイクロコンピュータとメモリ](http://www.kyoritsu-pub.co.jp/bookdetail/9784320021723)
* [PDP-11 Peripherals Handbook](http://bitsavers.trailing-edge.com/pdf/dec/pdp11/handbooks/PDP11_PeripheralsHbk_1976.pdf)
* KL11 teletype control manual
* [RK11-D and RK11-E controller manual](ftp://bitsavers.informatik.uni-stuttgart.de/www.computer.museum.uq.edu.au/pdf/EK-RK11D-MM-002%20RK11-D%20and%20RK11-E%20Moving%20Head%20Disk%20Drive%20Controller%20Manual.pdf)

## UNIX V6
* [はじめてのOSコードリーディング](http://www.amazon.co.jp/%E3%81%AF%E3%81%98%E3%82%81%E3%81%A6%E3%81%AEOS%E3%82%B3%E3%83%BC%E3%83%89%E3%83%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0-~UNIX-V6%E3%81%A7%E5%AD%A6%E3%81%B6%E3%82%AB%E3%83%BC%E3%83%8D%E3%83%AB%E3%81%AE%E3%81%97%E3%81%8F%E3%81%BF-Software-Design/dp/4774154644)
* [Lions’ Commentary on UNIX](http://www.amazon.co.jp/Lions%E2%80%99-Commentary-UNIX-Ascii-books/dp/4756118445)

## 参考にしたWebページ
