# パラメータパックの操作・判定

### 目次
- [count](#count)
- [count_if](#count_if)
- [find_if](#find_if)
- [exists](#exists)
- [exists_if](#exists_if)
- [index_of](#index_of)
- [push_back](#push_back)
- [push_front](#push_front)
- [reverse](#reverse)
- [has_type_parameters](#has_type_parameters)
- [copy](#copy)
- [is_same_types](#is_same_types)
- [contains](#contains)
- [get_front](#get_front)
- [concat_list](#concat_list)
- [get](#get)
- [extract_if](#extract_if)
- [remove_if](#remove_if)
- [unique](#unique)
- [is_unique](#is_unique)

## count
```cpp
namespace tuutil::mpl {
    template <class List>
    struct count {
        static constexpr std::size_t value = ...;
    };

    // 直接値の実行結果を取り出すエイリアス。
    template <class List>
    constexpr auto count_v = count<List>::value;
}
```
- テンプレートパラメータ
    - List - 型テンプレートパラメータパックまたは、非型テンプレートパラメータパックを持つ型
- メンバ
    - value - テンプレートパラメータパックの要素数

### 概要
`List`に指定された型が持つテンプレートパラメータパックの要素数を数えます。  
型、非型、テンプレート等が入り混じった複数のテンプレートパラメータを持つ型は指定できません。  

### 例
```cpp
#include <array>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 型テンプレートパラメータパックを持つ型のパラメータパック要素数を取得
constexpr auto number_of_parameters1 = mpl::count_v<
    mpl::type_list<int, char, float, double>
>;
static_assert(number_of_parameters1 == 4);

// 非型テンプレートパラメータパックを持つ型のパラメータパック要素数を取得
constexpr auto number_of_parameters2 = mpl::count_v<
    mpl::value_list<1, [](){}, std::array{'a','b','c'}>
>;
static_assert(number_of_parameters2 == 3);

// std::arrayは型テンプレートパラメータと、要素数を示す非型テンプレートパラメータの2つを持つため、
// 指定するとコンパイルエラーとなる
// constexpr auto error = mpl::count_v<std::array<int, 5>>;

int main() {}
```

## count_if
```cpp
namespace tuutil::mpl {
    template <class Pred, class TypeList>
    struct count_if {
        static constexpr std::size_t value = ...;
    };

    // 直接値の実行結果を取り出すエイリアス。
    template <class Pred, class TypeList>
    constexpr auto count_if_v = count_if<TypeList>::value;
}
```
- テンプレートパラメータ
    - Pred - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを1つだけ受け取り、真偽判定可能なコンパイル時メンバ定数`value`を返すメタ関数。
    - TypeList - 型テンプレートパラメータパックを持つ型
- メンバ
    - value - テンプレートパラメータパックの要素数

### 概要
`TypeList`へ渡された型が持つ型テンプレートパラメータパックのうち、`Pred`を適用した結果が真である要素数を数えます。  
型テンプレートパラメータパックを持つ型のみ実行可能です。

### 例
```cpp
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 型テンプレートパラメータパックを持つ型のパラメータパックの内、整数型の要素数を取得
constexpr auto number_of_parameters1 = mpl::count_if_v<
    mpl::quote<std::is_integral>,
    mpl::type_list<int, char, float, double>
>;
static_assert(number_of_parameters1 == 2);

int main() {}
```

## find_if
```cpp
namespace tuutil::mpl {
    template <class Pred, class TypeList>
    struct find_if {
        using type = ...;
        static constexpr int value = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class Pred, class TypeList>
    using find_if_t = find_if<Pred, TypeList>::type;

    // 直接値の実行結果を取り出すエイリアス。
    template <class Pred, class TypeList>
    static constexpr int find_if_v = find_if<Pred, TypeList>::value;
}
```
- テンプレートパラメータ
    - Pred - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを1つだけ受け取り、真偽判定可能なコンパイル時メンバ定数`value`を返すメタ関数。
    - TypeList - 型テンプレートパラメータパックを持つ型
- メンバ
    - type - 最初に見つかった型。結果なしの場合、[`mpl::ignore_type`](MplClasses#ignore_type)
    - value - 最初に見つかった型の位置。結果なしの場合、`-1`

### 概要
`TypeList`へ渡された型が持つ型テンプレートパラメータパックのうち、`Pred`を適用した結果が真である最初の型及び型の位置を取得します。 

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using found_integral = mpl::find_if<
    mpl::quote<std::is_integral>,
    mpl::type_list<void, int, float, char>
>;
static_assert(std::is_same_v<found_integral::type, int>);
static_assert(found_integral::value == 1);

using not_found = mpl::find_if<
    mpl::quote<std::is_integral>,
    mpl::type_list<void, float>
>;
static_assert(std::is_same_v<not_found::type, mpl::ignore_type>);
static_assert(not_found::value == -1);

int main() {}
```

## exists
```cpp
namespace tuutil::mpl {
    template <class T, class TypeList>
    struct exists {
        static constexpr bool value = ...;
    };

    // 直接値の実行結果を取り出すエイリアス。
    template <class T, class TypeList>
    constexpr auto exists_v = exists<T, TypeList>::value;
}
```
- テンプレートパラメータ
    - T - 任意の型テンプレートパラメータ
    - TypeList - 型テンプレートパラメータパックを持つ型
- メンバ
    - value - `T`が`TypeList`の持つパラメータパック内に存在している場合真

### 概要
`T`が`TypeList`の持つパラメータパック内に存在しているか判定します。

### 例
```cpp
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// intが存在するか判定
static_assert(mpl::exists_v<int, mpl::type_list<char, void, int, float>>);
static_assert(!mpl::exists_v<int, mpl::type_list<char, void, double, float>>);

int main() {}
```

## exists_if
```cpp
namespace tuutil::mpl {
    template <MetaCallable Pred, class TypeList>
    struct exists_if {
        static constexpr bool value = ...;
    };

    // 直接値の実行結果を取り出すエイリアス。
    template <MetaCallable Pred, class TypeList>
    constexpr auto exists_if_v = exists_if<Pred, TypeList>::value;
}
```
- テンプレートパラメータ
    - Pred - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを1つだけ受け取り、真偽判定可能なコンパイル時メンバ定数`value`を返すメタ関数。
    - TypeList - 型テンプレートパラメータパックを持つ型
- メンバ
    - value - `Pred`の実行結果真となる型が`TypeList`の持つパラメータパック内に存在している場合真

### 概要
`TypeList`へ渡された型が持つ型テンプレートパラメータパックのうち、`Pred`を適用した結果が真である型が存在しているかどうか判定します。 

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using quoted_is_integral = mpl::quote<std::is_integral>;

// 整数型が存在するか判定するメタ関数を定義
template <class TypeList>
using exists_integral = mpl::apply<
    mpl::bind<mpl::quote<mpl::exists_if>, quoted_is_integral>,
    TypeList
>;
template <class TypeList>
constexpr auto exists_integral_v = exists_integral<TypeList>::value;

static_assert(exists_integral_v<mpl::type_list<void, float, char, double>>);
static_assert(exists_integral_v<mpl::type_list<void, short, float, double>>);
static_assert(!exists_integral_v<mpl::type_list<void, std::true_type, float, double>>);

int main() {}
```

## index_of
```cpp
namespace tuutil::mpl {
    template <class T, class TypeList>
    struct index_of {
        static constexpr int value = ...;
    };

    // 直接値の実行結果を取り出すエイリアス。
    template <class T, class TypeList>
    constexpr auto index_of_v = index_of<T, TypeList>::value;
}
```
- テンプレートパラメータ
    - T - 任意の型テンプレートパラメータ
    - TypeList - 型テンプレートパラメータパックを持つ型
- メンバ
    - value - 最初に見つかった`T`と一致する型の位置。結果なしの場合、`-1`

### 概要
`TypeList`の持つテンプレートパラメータパックの要素のうち、`T`と同じ型の位置を取得します。  
`TypeList`の持つテンプレートパラメータパックに`T`が含まれない場合、`-1`が返されます。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

constexpr auto int_position = mpl::index_of_v<
    int,
    mpl::type_list<void, int, float, char>
>;
static_assert(int_position == 1);

constexpr auto not_found = mpl::index_of_v<
    int,
    mpl::type_list<void, float>
>;
static_assert(not_found == -1);

int main() {}
```

## push_back

## push_front

## reverse

## has_type_parameters

## copy

## is_same_types

## contains

## get_front

## concat_list

## get

## extract_if

## remove_if

## unique

## is_unique
