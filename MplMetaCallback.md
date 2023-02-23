# mpl メタ関数の高階関数化
テンプレート型であるメタ関数を、型テンプレートパラメータの文脈で使用できるように変換し、変換後の型にテンプレート引数を適用して実行し、元のメタ関数と同じ結果を得られる機能を提供しています。  
Callableオブジェクト、`std::invoke`, `std::bind_front`あたりのメタ関数版であるイメージです。

### 目次
- [quote](#quote)
- [bind](#bind)
- [apply](#apply)
- [flip](#flip)
- [relay](#relay)
- [apply_list](#apply_list)

## quote
```cpp
template <template <class...> class MetaF>
struct quote {};
```
- テンプレートパラメータ
    - MetaF - 任意数の型テンプレートパラメータをとるメタ関数

### 概要
テンプレート型であるメタ関数を、型テンプレートパラメータの文脈で使用できるように変換します。  
なお、quoteに指定するテンプレート型はコンパイル時静的メンバ定数`value`またはメンバ型`type`を持っている必要があります。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 任意数の型テンプレートパラメータをとるメタ関数をquoteで型に変換
using quoted_is_integral = mpl::quote<std::is_integral>;
using quoted_is_same = mpl::quote<std::is_same>;
using quoted_conjunction = mpl::quote<std::conjunction>;

// 実行前のメタ関数を型テンプレートパラメータとして指定可能
using type_list1 = mpl::type_list<int, quoted_is_integral, float, quoted_is_same, std::true_type, quoted_conjunction>;

int main() {}
```

## bind
```cpp
template <class QuotedMetaF, class... PartialArgs>
struct bind {};
```
- テンプレートパラメータ
    - QuotedMetaF - `mpl::quote`または`mpl::bind`実行済みのメタ関数
    - PartialArgs - 前から順に部分適用するテンプレートパラメータ

### 概要
`mpl::quote`または`mpl::bind`実行済みのメタ関数に対してテンプレートパラメータの部分適用を行います。  
`std::bind_front`のメタ関数版のイメージです。  
`mpl::bind`では元のメタ関数に指定するテンプレートパラメータの数より、多くのテンプレートパラメータを束縛できてしまうが、以下の`mpl::apply`等でコンパイルエラーとなってしまうため、元のテンプレートパラメータの数より束縛したパラメータの数が多くならないよう注意されたし。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

template <class T1, class T2, class T3>
struct three_args_meta_function { using type = T1; };

using quoted = mpl::quote<three_args_meta_function>;

// 任意数の引数を部分適用可能
using binded1 = mpl::bind<quoted, int>;
using binded2 = mpl::bind<quoted, float, char>;

// quote, bindされたメタ関数を型として部分適用することも可能
using binded3 = mpl::bind<quoted, int, quoted, binded1>;

// 特に意味はないが、1つも部分適用しないことも可能
using binded4 = mpl::bind<quoted>;

// bindした物に対してさらに追加で部分適用可能
using binded_binded1 = mpl::bind<binded1, short, bool>;

// 部分適用したメタ関数を型テンプレートパラメータとして指定可能
using type_list1 = mpl::type_list<int, quoted, binded1, binded_binded1>;

int main() {}
```

## apply
## flip
## relay
## apply_list
