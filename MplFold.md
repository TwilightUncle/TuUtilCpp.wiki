# 畳み込み
テンプレートパラメータパックに対して畳み込みを行います。  
C++の言語機能として、[畳み込み式](https://cpprefjp.github.io/lang/cpp17/folding_expressions.html)が存在しますが、本ライブラリにおける畳み込みは、値ではなく**型**の状態で行います。  

### 目次
- [foldl](#foldl)
- [foldr](#foldr)

## foldl
```cpp
namespace tuutil::mpl {
    template <class F, class Init, class TypeList>
    struct foldl {
        using type = ...;
    }

    // 直接結果型を取り出すエイリアス
    template <class F, class Init, class TypeList>
    using foldl_t = foldl<F, Init, TypeList>::type;
}
```
- テンプレートパラメータ
    - F - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを2つ受け取り、メンバ型`type`を返すメタ関数。
    - Init - 畳み込みの初期値として利用する型テンプレートパラメータ
    - TypeList - 型パラメータパックを持つ型
- メンバ
    - type - 結果型が格納される。

### 概要
左畳み込みを行います。

### 例
```cpp
#include <array>
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// メモリサイズが大きいほうの型を取得するメタ関数を定義
template <class L, class R>
using get_max = std::conditional<(sizeof(L) > sizeof(R)), L, R>;
template <class L, class R>
using get_max_t = get_max<L, R>::type;

// テンプレートパラメータパックの内、一番サイズの大きい型を取得する
using max_type1 = mpl::foldl_t<
    mpl::quote<get_max>,
    char,
    mpl::type_list<int, float, long long, std::array<char, 25>, double>
>;

// foldlを使用せずに書いた同様の処理
using max_type2 = get_max_t<
    get_max_t<
        get_max_t<
            get_max_t<
                get_max_t<char, int>,
                float
            >, long long
        >, std::array<char, 25>
    >, double
>;

static_assert(std::is_same_v<max_type1, max_type2>);
static_assert(std::is_same_v<max_type1, std::array<char, 25>>);

int main() {}
```

## foldr
```cpp
namespace tuutil::mpl {
    template <class F, class Init, class TypeList>
    struct foldr {
        using type = ...;
    }

    // 直接結果型を取り出すエイリアス
    template <class F, class Init, class TypeList>
    using foldr_t = foldr<F, Init, TypeList>::type;
}
```
- テンプレートパラメータ
    - F - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを2つ受け取り、メンバ型`type`を返すメタ関数。
    - Init - 畳み込みの初期値として利用する型テンプレートパラメータ
    - TypeList - 型パラメータパックを持つ型
- メンバ
    - type - 結果型が格納される。

### 概要
右畳み込みを行います。

### 例
```cpp
#include <array>
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// メモリサイズが大きいほうの型を取得するメタ関数を定義
template <class L, class R>
using get_max = std::conditional<(sizeof(L) > sizeof(R)), L, R>;
template <class L, class R>
using get_max_t = get_max<L, R>::type;

// テンプレートパラメータパックの内、一番サイズの大きい型を取得する
using max_type1 = mpl::foldr_t<
    mpl::quote<get_max>,
    char,
    mpl::type_list<int, float, long long, std::array<char, 25>, double>
>;

// foldrを使用せずに書いた同様の処理
using max_type2 = get_max_t<
    int, get_max_t<
        float, get_max_t<
            long long, get_max_t<
                std::array<char, 25>,
                get_max_t<double, char>
            >
        >
    >
>;

static_assert(std::is_same_v<max_type1, max_type2>);
static_assert(std::is_same_v<max_type1, std::array<char, 25>>);

int main() {}
```
