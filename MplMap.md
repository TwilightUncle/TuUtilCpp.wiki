# map
テンプレートパラメータパックの全要素に対してメタ関数を適用します。  

### 目次
- [map](#map)
- [map_if](#map_if)
- [t_v_map](#t_v_map)

## map
```cpp
namespace tuutil::mpl {
    template <class QuotedMetaF, class TypeList>
    struct map {
        using type = ...;
    };

    // 結果の型を直接取得するエイリアス
    template <class QuotedMetaF, class TypeList>
    using map_t = map<F, TypeList>::type;
}
```
- テンプレートパラメータ
    - QuotedMetaF - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みのメタ関数。メタ関数が受け取るパラメータ数は1つでなければいけない。また、必ずメンバ型`type`を持っていること。
    - TypeList - 型パラメータパックを持つ型
- メンバ
    - type - 結果が格納される。

### 概要
`TypeList`へ渡された型が持つ型テンプレートパラメータパックの全要素に`QuotedMetaF`を適用します。

### 例
```cpp
#include <tuple>
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using maped1 = mpl::map_t<mpl::quote<std::add_const>, mpl::type_list<int, char, float>>;
static_assert(std::is_same_v<maped1, mpl::type_list<const int, const char, const float>>);

// TypeListに渡すテンプレート型が結果に対してもそのまま利用される
// そのため、tupleを渡せば、結果もtupleとなる
using maped2 = mpl::map_t<mpl::quote<std::add_const>, std::tuple<int, char, float>>;
static_assert(std::is_same_v<maped2, std::tuple<const int, const char, const float>>);

int main() {}
```

## map_if
```cpp
namespace tuutil::mpl {
    template <class Pred, class F, class TypeList>
    struct map_if {
        using type = ...;
    };

    // 結果の型を直接取得するエイリアス
    template <class Pred, class F, class TypeList>
    using map_if_t = map_if<Pred, F, TypeList>::type;
}
```
- テンプレートパラメータ
    - Pred - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを一つだけ受け取り、真偽判定可能なコンパイル時メンバ定数`value`を返すメタ関数。
    - F - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを一つだけ受け取り、メンバ型`type`を返すメタ関数。
    - TypeList - 型パラメータパックを持つ型
- メンバ
    - type - 結果が格納される。

### 概要
`TypeList`へ渡された型が持つ型テンプレートパラメータパックのうち、`Pred`を適用した結果が真である要素全てに`F`を適用します。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 全ての整数型にconstを付与する
using maped = mpl::map_if_t<mpl::quote<std::is_integral>, mpl::quote<std::add_const>, mpl::type_list<int, char, float, double>>;
static_assert(std::is_same_v<maped, mpl::type_list<const int, const char, float, double>>);

int main() {}
```

## t_v_map
```cpp
namespace tuutil::mpl {
    template <class F, class TypeList>
    struct t_v_map {
        using type = ...;
    };

    // 結果の型を直接取得するエイリアス
    template <class F, class TypeList>
    using t_v_map_t = t_v_map<F, TypeList>::type;
}
```
- テンプレートパラメータ
    - F - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを一つだけ受け取り、コンパイル時メンバ定数`value`を返すメタ関数。
    - TypeList - 型パラメータパックを持つ型
- メンバ
    - type - 結果が格納される。

### 概要
`TypeList`へ渡された型が持つ型テンプレートパラメータパックの全要素に`F`を適用します。  
[`mpl::map`](#map)との違いは、結果が非型テンプレートパラメータパックとなることです。  
結果は[`mpl::value_list`](MplClasses#value_list)として返却されます。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using maped = mpl::t_v_map_t<mpl::quote<std::is_integral>, mpl::type_list<int, char, float, double>>;
static_assert(std::is_same_v<maped, mpl::value_list<true, true, false, false>>);

int main() {}
```
