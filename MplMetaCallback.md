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
namespace tuutil::mpl {
    template <template <class...> class MetaF>
    struct quote {};
}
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
namespace tuutil::mpl {
    template <class QuotedMetaF, class... PartialArgs>
    struct bind {};
}
```
- テンプレートパラメータ
    - QuotedMetaF - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みのメタ関数
    - PartialArgs - 前から順に部分適用するテンプレートパラメータ

### 概要
[`mpl::quote`](#quote)または`mpl::bind`実行済みのメタ関数に対してテンプレートパラメータの部分適用を行います。  
`mpl::bind`では元のメタ関数に指定するテンプレートパラメータの数より、多くのテンプレートパラメータを束縛できてしまいますが、以下の[`mpl::apply`](#apply)等でコンパイルエラーとなってしまうため、元のテンプレートパラメータの数より束縛したパラメータの数が多くならないよう注意されたし。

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
using binded3 = mpl::bind<quoted, quoted, int, binded1>;

// 特に意味はないが、1つも部分適用しないことも可能
using binded4 = mpl::bind<quoted>;

// bindした物に対してさらに追加で部分適用可能
using binded_binded1 = mpl::bind<binded1, short, bool>;

// 部分適用したメタ関数を型テンプレートパラメータとして指定可能
using type_list1 = mpl::type_list<int, quoted, binded1, binded_binded1>;

int main() {}
```

## apply
```cpp
namespace tuutil::mpl {
    template <class QuotedMetaF, class... Args>
    struct apply {
        using type = ...;
        static constexpr auto value = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。元のメタ関数に型メンバ type が存在しない場合は呼び出そうとするとコンパイルエラー
    template <class QuotedMetaF, class... Args>
    using apply_t = apply<QuotedMetaF, Args...>::type;

    // 直接値の実行結果を取り出すエイリアス。元のメタ関数にコンパイル時定数メンバ value が存在しない場合は呼び出そうとするとコンパイルエラー
    template <class QuotedMetaF, class... Args>
    constexpr auto apply_v = apply<QuotedMetaF, Args...>::value;
}
```
- テンプレートパラメータ
    - QuotedMetaF - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みのメタ関数
    - Args - 指定されたQuotedMetaFに応じた数の型テンプレートパラメータ
- メンバ
    - type - 型の結果が格納される。※元のメタ関数に該当メンバが存在する場合のみ
    - value - 値の結果が格納される。※元のメタ関数に該当メンバが存在する場合のみ

### 概要
`mpl::quote`または`mpl::bind`実行済みのメタ関数にテンプレートパラメータを適用し、結果を取得します。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 値を得るメタ関数実行の例
using quoted_is_same = mpl::quote<std::is_same>;
using binded1 = mpl::bind<quoted_is_same, int>;
using binded2 = mpl::bind<quoted_is_same, quoted_is_same>;
using false_f = mpl::bind<binded2, int>;

static_assert(mpl::apply<quoted_is_same, char, char>::value, "Same as 'std::is_same<char, char>::value'.");
static_assert(mpl::apply_v<binded1, int>, "Same as 'std::is_same_v<int, int>'.");
static_assert(!mpl::apply_v<false_f>, "Same as '!std::is_same_v<quoted_is_same, int>'.");

// 適用されるテンプレートパラメータが多すぎるため、コンパイルエラー
// constexpr auto error1 = mpl::apply_v<false_f, double>;

// 適用されるテンプレートパラメータが少なすぎるため、コンパイルエラー
// constexpr auto error2 = mpl::apply_v<quoted_is_same, int>;

// 型を得るメタ関数実行の例
using quoted_add_const = mpl::quote<std::add_const>;
using quoted_remove_const = mpl::quote<std::remove_const>;

static_assert(std::is_same_v<mpl::apply<quoted_add_const, int>::type, const int>, "Same as 'std::add_const<int>::type'.");
static_assert(std::is_same_v<mpl::apply_t<quoted_remove_const, const int>, int>, "Same as 'std::remove_const_t<const int>'.");

int main() {}
```

## flip
```cpp
namespace tuutil::mpl {
    template <class QuotedMetaF, class Arg2, class Arg1>
    using flip = apply<F, Arg1, Arg2>;

    // 直接型の実行結果を取り出すエイリアス。
    template <class QuotedMetaF, class Arg2, class Arg1>
    using flip_t = flip<F, Arg2, Arg1>::type;

    // 直接値の実行結果を取り出すエイリアス。
    template <class QuotedMetaF, class Arg2, class Arg1>
    constexpr auto flip_v = flip<F, Arg2, Arg1>::value;
}
```
- テンプレートパラメータ
    - QuotedMetaF - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みのメタ関数
    - Arg2 - QuotedMetaFを実行する際、第2引数として渡す型テンプレートパラメータ
    - Arg1 - QuotedMetaFを実行する際、第1引数として渡す型テンプレートパラメータ
- メンバ - [apply](#apply)を参照

### 概要
2つの型テンプレートパラメータを受け取り、順番を入れ替えてメタ関数を実行します。  
`mpl::apply`のエイリアスとして定義されており、部分適用と併せて使用することを想定しています。  

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using quoted_is_convertible = mpl::quote<std::is_convertible>;
static_assert(mpl::flip_v<quoted_is_convertible, double, int>, "Same as 'std::is_convertible_v<int, double>'.");

class BaseClass {};
class DerivedClass : BaseClass {};

// 部分適用により、上記定義の BaseClass を継承した型か判定するメタ関数を作成
using is_derived_BaseClass = mpl::bind<
    mpl::quote<std::is_base_of>,
    BaseClass
>;

// 部分適用により、上記定義の DerivedClass の基底型か判定するメタ関数を作成
// flipを使用することで、is_base_ofの第2引数を先に部分適用させている
using is_base_of_DerivedClass = mpl::bind<
    mpl::quote<mpl::flip>,
    mpl::quote<std::is_base_of>,
    DerivedClass
>;

static_assert(mpl::apply_v<is_derived_BaseClass, DerivedClass>, "Same as 'std::is_base_of_v<BaseClass, DerivedClass>'.");
static_assert(mpl::apply_v<is_base_of_DerivedClass, BaseClass>, "Same as 'std::is_base_of_v<BaseClass, DerivedClass>'.");

int main() {}
```

## relay
```cpp
namespace tuutil::mpl {
    template <class Arg, class QuotedMetaFuncList>
    struct relay {
        using type = ...;
        static constexpr auto value = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class Arg, class QuotedMetaFuncList>
    using relay_t = relay<Arg, QuotedMetaFuncList>::type;

    // 直接値の実行結果を取り出すエイリアス。
    template <class Arg, class QuotedMetaFuncList>
    constexpr auto relay_v = relay<Arg, QuotedMetaFuncList>::value;
}
```
- テンプレートパラメータ
    - Arg - 型テンプレートパラメータ。QuotedMetaFuncListが持つ各メタ関数に順番に食わせていく。
    - QuotedMetaF - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みのメタ関数。全て1つだけ型パラメータを受け取るメタ関数でなければならない
- メンバ
    - type - 型の結果が格納される。※最後に実行したメタ関数に該当メンバが存在する場合のみ
    - value - 値の結果が格納される。※最後に実行したメタ関数に該当メンバが存在する場合のみ

### 概要
型リストとして渡した複数のメタ関数に、テンプレートパラメータを食わせ、その結果を次のメタ関数に食わせ、といった処理を実行します。  
1つの式で書こうとすると、呼び出し階層が深くなってしまうが、新たに型エイリアスを定義するほどでもないような場合に、使用することを想定しています。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// mpl::relay未使用版
using not_use_relay = std::add_pointer_t<
    std::add_const_t<
        std::make_signed_t<unsigned int>
    >
>;

// mpl::relay使用版
using use_relay = mpl::relay_t<
    unsigned int,
    mpl::type_list<
        mpl::quote<std::make_signed>,
        mpl::quote<std::add_const>,
        mpl::quote<std::add_pointer>
    >
>;

// not_use_relay, use_relayどちらも行っている処理は一緒
static_assert(std::is_same_v<not_use_relay, use_relay>, "Both are 'const int *'.");

int main() {}
```

## apply_list
```cpp
namespace tuutil::mpl {
    template <class QuotedMetaF, class ArgList>
    struct apply_list {
        using type = ...;
        static constexpr auto value = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class QuotedMetaF, class ArgList>
    using apply_list_t = apply_list<F, ArgList>::type;

    // 直接値の実行結果を取り出すエイリアス。
    template <class QuotedMetaF, class ArgList>
    constexpr auto apply_list_v = apply_list<F, ArgList>::value;
}
```
- テンプレートパラメータ
    - QuotedMetaF - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みのメタ関数
    - ArgList - 指定されたQuotedMetaFに応じた数の型テンプレートパラメータを持つ型
- メンバ
    - type - 型の結果が格納される。※元のメタ関数に該当メンバが存在する場合のみ
    - value - 値の結果が格納される。※元のメタ関数に該当メンバが存在する場合のみ

### 概要
`mpl::quote`または`mpl::bind`実行済みのメタ関数にテンプレートパラメータを適用し、結果を取得します。  
[`mpl::apply`](#apply)との違いは、メタ関数に渡すテンプレートパラメータを[`mpl::type_list`](MplClasses#type_list)のようなテンプレートパラメータパックを持つ型にまとめるところです。

### 例
```cpp
#include <tuple>
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using quoted_is_same = mpl::quote<std::is_same>;

// mpl::applyとの比較。
static_assert(
    // apply_listは引数となる型パラメータをtype_listでくくっている
    mpl::apply_list_v<quoted_is_same, mpl::type_list<int, int>> &&
    // tupleのような型テンプレートパラメータを受け取るクラスでも可能
    mpl::apply_list_v<quoted_is_same, std::tuple<int, int>> &&
    // applyで同様の処理を行う
    mpl::apply_v<quoted_is_same, int, int>
);

int main() {}
```
