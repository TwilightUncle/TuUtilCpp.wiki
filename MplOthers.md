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
- [get_back](#get_back)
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
    - T - 任意の型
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
```cpp
namespace tuutil::mpl {
    template <class TypeList, class T>
    struct push_back {
        using type = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class TypeList, class T>
    using push_back_t = push_back<TypeList, T>::type;
}
```
- テンプレートパラメータ
    - TypeList - 型テンプレートパラメータパックを持つ型
    - T - 任意の型
- メンバ
    - type - 結果の型

### 概要
`TypeList`が持つパラメータパックの最後尾に、`T`を加えます。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

static_assert(std::is_same_v<
    mpl::push_back_t<mpl::type_list<int, void, char, float>, double>,
    mpl::type_list<int, void, char, float, double>
>);

int main() {}
```

## push_front
```cpp
namespace tuutil::mpl {
    template <class TypeList, class T>
    struct push_front {
        using type = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class TypeList, class T>
    using push_front_t = push_front<TypeList, T>::type;
}
```
- テンプレートパラメータ
    - TypeList - 型テンプレートパラメータパックを持つ型
    - T - 任意の型
- メンバ
    - type - 結果の型

### 概要
`TypeList`が持つパラメータパックの先頭に、`T`を加えます。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

static_assert(std::is_same_v<
    mpl::push_front_t<mpl::type_list<int, void, char, float>, double>,
    mpl::type_list<double, int, void, char, float>
>);

int main() {}
```

## reverse
```cpp
namespace tuutil::mpl {
    template <class List>
    struct reverse {
        using type = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class List>
    using reverse_t = reverse<List>::type;
}
```
- テンプレートパラメータ
    - List - 型テンプレートパラメータパックまたは、非型テンプレートパラメータパックを持つ型
- メンバ
    - type - 結果の型

### 概要
`List`が持つテンプレートパラメータパックの並びを反転します。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

static_assert(std::is_same_v<
    mpl::reverse_t<mpl::type_list<void, int, float>>,
    mpl::type_list<float, int, void>
>);

static_assert(std::is_same_v<
    mpl::reverse_t<mpl::value_list<nullptr, char(2), float(3)>>,
    mpl::value_list<float(3), char(2), nullptr>
>);

int main() {}
```

## has_type_parameters
```cpp
namespace tuutil::mpl {
    template <class T>
    struct has_type_parameters {
        static constexpr bool value = ...;
    };

    // 直接値の実行結果を取り出すエイリアス。
    template <class T>
    constexpr auto has_type_parameters_v = has_type_parameters<T>::value;
}
```
- テンプレートパラメータ
    - T - 任意の型
- メンバ
    - value - 結果の真偽値

### 概要
型`T`が1つ以上の型テンプレートパラメータを持っているか判定します。  
ただし、型テンプレートパラメータを保持していても、非型/テンプレートテンプレートパラメータを同時に保持している場合は`false`となります。

### 例
```cpp
#include <vector>
#include <array>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 型テンプレートパラメータのみを持つ型のため、結果はtrue
static_assert(mpl::has_type_parameters_v<mpl::type_list<int, char, double>>);
static_assert(mpl::has_type_parameters_v<std::vector<int>>);
static_assert(mpl::has_type_parameters_v<std::tuple<int, char, double>>);

// テンプレートパラメータを持たない型のため、結果はfalse
static_assert(!mpl::has_type_parameters_v<int>);

// 非型テンプレートパラメータを持つ型のため、結果はfalse
static_assert(!mpl::has_type_parameters_v<mpl::value_list<int(1), char(2), nullptr>>);

// テンプレートテンプレートパラメータを持つ型のため、結果はfalse
static_assert(!mpl::has_type_parameters_v<mpl::quote<std::is_integral>>);

// 型テンプレートパラメータを持ってはいるが、非型テンプレートパラメータを保持しているため、結果はfalse
static_assert(!mpl::has_type_parameters_v<std::array<int, 4>>);

int main() {}
```

## copy
```cpp
namespace tuutil::mpl {
    template <class Src, LiftedList Dest>
    struct copy {
        using type = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class Src, LiftedList Dest>
    using copy_t = copy<Src, Dest>::type;
}
```
- テンプレートパラメータ
    - Src - 型テンプレートパラメータパックを持つ型
    - Dest - 型テンプレートパラメータパックを持つことが可能な、空の型。`mpl::lift`が適用済みであること。
- メンバ
    - type - 結果の型

### 概要
`Src`が持つテンプレートパラメータパックの内容を、`Dest`のテンプレートパラメータパックとして複製します。

### 例
```cpp
#include <tuple>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using t_list = mpl::type_list<int, char, double>;
using lifted_tuple = mpl::lift<std::tuple>;

static_assert(std::is_same_v<
    mpl::copy_t<t_list, lifted_tuple>,
    std::tuple<int, char, double>
>);

int main() {}
```

## is_same_types
```cpp
namespace tuutil::mpl {
    template <class List>
    struct is_same_types {
        static constexpr bool value = ...;
    };

    // 直接値の実行結果を取り出すエイリアス。
    template <class List>
    constexpr auto is_same_types_v = is_same_types<List>::value;
}
```
- テンプレートパラメータ
    - List - 型テンプレートパラメータパックまたは、非型テンプレートパラメータパックを持つ型
- メンバ
    - value - 結果の真偽値

### 概要
`List`が持つパラメータパックの型が全て同じ場合、`true`となります。  
1つでも異なる型が含まれていた場合は、`false`となります。 

### 例
```cpp
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 型テンプレートパラメータパックの場合
static_assert(mpl::is_same_types_v<mpl::type_list<int, int, int>>);
static_assert(!mpl::is_same_types_v<mpl::type_list<int, int, int, char>>);

// 非型テンプレートパラメータパックの場合(値については考慮されず、値の型のみを判定材料とする)
static_assert(mpl::is_same_types_v<mpl::value_list<int(1), int(2), int(3)>>);
static_assert(!mpl::is_same_types_v<mpl::value_list<int(1), char(2), int(3)>>);

int main() {}
```

## contains
[`mpl::exists`](MplOthers#exists)と同様の機能のため、そちらを参照ください。

## get_front
```cpp
namespace tuutil::mpl {
    template <class List>
    struct get_front {
        using type = ...;
        static constexpr auto value = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class TypeList>
    using get_front_t = get_front<TypeList>::type;

    // 直接値の実行結果を取り出すエイリアス。
    template <class ValueList>
    constexpr auto get_front_v = get_front<ValueList>::value;
}
```
- テンプレートパラメータ
    - List - 型テンプレートパラメータパックまたは、非型テンプレートパラメータパックを持つ型
- メンバ
    - type - 結果の型。`List`に型テンプレートパラメータパックを持つ型を指定した場合のみ有効な結果を得られる
    - value - 結果の値。`List`に非型テンプレートパラメータパックを持つ型を指定した場合のみ有効な結果を得られる

### 概要
`List`に指定したテンプレートパラメータパックの先頭要素を取得します。  
型テンプレートパラメータパックを指定した場合は、`type`に結果が、非型テンプレートパラメータパックを指定した場合は、`value`に結果が格納されます。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using t_list = mpl::type_list<int, char, float, double>;
static_assert(std::is_same_v<mpl::get_front_t<t_list>, int>);

using v_list = mpl::value_list<int(1), char(2), float(3), double(4)>;
static_assert(mpl::get_front_v<v_list> == int(1));

int main() {}
```

## get_back
```cpp
namespace tuutil::mpl {
    template <class List>
    struct get_back {
        using type = ...;
        static constexpr auto value = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class TypeList>
    using get_back_t = get_back<TypeList>::type;

    // 直接値の実行結果を取り出すエイリアス。
    template <class ValueList>
    constexpr auto get_back_v = get_back<ValueList>::value;
}
```
- テンプレートパラメータ
    - List - 型テンプレートパラメータパックまたは、非型テンプレートパラメータパックを持つ型
- メンバ
    - type - 結果の型。`List`に型テンプレートパラメータパックを持つ型を指定した場合のみ有効な結果を得られる
    - value - 結果の値。`List`に非型テンプレートパラメータパックを持つ型を指定した場合のみ有効な結果を得られる

### 概要
`List`に指定したテンプレートパラメータパックの最後尾の要素を取得します。  
型テンプレートパラメータパックを指定した場合は、`type`に結果が、非型テンプレートパラメータパックを指定した場合は、`value`に結果が格納されます。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using t_list = mpl::type_list<int, char, float, double>;
static_assert(std::is_same_v<mpl::get_back_t<t_list>, double>);

using v_list = mpl::value_list<int(1), char(2), float(3), double(4)>;
static_assert(mpl::get_back_v<v_list> == double(4));

int main() {}
```

## concat_list
```cpp
namespace tuutil::mpl {
    template <class... Lists>
    struct concat_list {
        using type = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class... Lists>
    using concat_list_t = concat_list<Lists...>::type;
}
```
- テンプレートパラメータ
    - Lists - 1つ以上の型テンプレートパラメータパックまたは、非型テンプレートパラメータパックを持つ型。ただし、パラメータパックを保持するテンプレート型は全て同じでなければならない。
- メンバ
    - type - 結果の型

### 概要
1つ以上のテンプレートパラメータパックを持つ型のパラメータパックをつなげ、1つの型として返します。

### 例
```cpp
#include <tuple>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 型テンプレートパラメータパックを持つ型を1つだけ指定
using concated_type_list1 = mpl::concat_list_t<mpl::type_list<int, char>>;
static_assert(std::is_same_v<concated_type_list1, mpl::type_list<int, char>>);

// 型テンプレートパラメータパックを持つ型を複数指定
using concated_type_list2 = mpl::concat_list_t<
    mpl::type_list<int, char>,
    mpl::type_list<short, float, void>,
    mpl::type_list<double>
>;
static_assert(std::is_same_v<concated_type_list2, mpl::type_list<int, char, short, float, void, double>>);

// 非型テンプレートパラメータパックを持つ型を1つだけ指定
using concated_value_list1 = mpl::concat_list_t<mpl::value_list<int(1), char(2)>>;
static_assert(std::is_same_v<concated_value_list1, mpl::value_list<int(1), char(2)>>);

// 非型テンプレートパラメータパックを持つ型を複数指定
using concated_value_list2 = mpl::concat_list_t<
    mpl::value_list<int(1), char(2)>,
    mpl::value_list<short(3), float(4), nullptr>,
    mpl::value_list<double(5)>
>;
static_assert(std::is_same_v<concated_value_list2, mpl::value_list<int(1), char(2), short(3), float(4), nullptr, double(5)>>);

// パラメータパックを保持する異なるテンプレート型が指定されているため、以下コメントアウトを外すと、コンパイルエラー
// using error = mpl::concat_list_t<mpl::type_list<int, char>, std::tuple<short, float, void>>;

int main() {}
```

## get
```cpp
namespace tuutil::mpl {
    template <std::size_t N, class List>
    struct get {
        using type = ...;
        static constexpr auto value = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <std::size_t N, class TypeList>
    using get_t = get<N, TypeList>::type;

    // 直接値の実行結果を取り出すエイリアス。
    template <std::size_t N, class ValueList>
    constexpr auto get_v = get<N, ValueList>::value;
}
```
- テンプレートパラメータ
    - N - 取得したいパラメータのある位置を符号なし整数で指定する。`List`が持つパラメータパックの要素数以上の値を指定した場合、コンパイルエラー
    - List - 型テンプレートパラメータパックまたは、非型テンプレートパラメータパックを持つ型
- メンバ
    - type - 結果の型。`List`に型テンプレートパラメータパックを持つ型を指定した場合のみ有効な結果を得られる
    - value - 結果の値。`List`に非型テンプレートパラメータパックを持つ型を指定した場合のみ有効な結果を得られる

### 概要
`List`が持つパラメータパックの内、`N`で指定した位置にあるパラメータを取得します。  
型テンプレートパラメータパックを指定した場合は、`type`に結果が、非型テンプレートパラメータパックを指定した場合は、`value`に結果が格納されます。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 型テンプレートパラメータパックの要素を取得
using t_list = mpl::type_list<int, float, void>;
static_assert(std::is_same_v<mpl::get_t<0, t_list>, int>);
static_assert(std::is_same_v<mpl::get_t<1, t_list>, float>);
static_assert(std::is_same_v<mpl::get_t<2, t_list>, void>);

// 要素数以上の値をNに指定するとコンパイルエラー
// using error1 = mpl::get_t<3, t_list>;

// 非型テンプレートパラメータパックの要素を取得
using v_list = mpl::value_list<int(1), float(2), nullptr>;
static_assert(mpl::get_v<0, v_list> == int(1));
static_assert(mpl::get_v<1, v_list> == float(2));
static_assert(mpl::get_v<2, v_list> == nullptr);

// 要素数以上の値をNに指定するとコンパイルエラー
// constexpr auto error2 = mpl::get_v<3, v_list>;

int main() {}
```

## extract_if
```cpp
namespace tuutil::mpl {
    template <class Pred, class TypeList>
    struct extract_if {
        using type = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class Pred, class TypeList>
    using extract_if_t = extract_if<Pred, TypeList>::type;
}
```
- テンプレートパラメータ
    - Pred - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを1つだけ受け取り、真偽判定可能なコンパイル時メンバ定数`value`を返すメタ関数。
    - TypeList - 型テンプレートパラメータパックを持つ型
- メンバ
    - type - 結果の型

### 概要
`TypeList`で指定した型が持つパラメータパックの内、`Pred`の結果が`true`である要素のみ抽出します。  
`Pred`の結果が`true`の要素が1つも存在しなかった場合は、結果が[`mpl::ignore_type`](MplClasses#ignore_type)となります。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

template <class TypeList>
using extract_integral_type = mpl::extract_if_t<mpl::quote<std::is_integral>, TypeList>;

// 整数型のみ抽出
using t_list1 = mpl::type_list<int, char, float, double>;
static_assert(std::is_same_v<extract_integral_type<t_list1>, mpl::type_list<int, char>>);

// 全て整数型だった場合、パラメータパックの内容に変更はない
using t_list2 = mpl::type_list<int, char, short>;
static_assert(std::is_same_v<extract_integral_type<t_list2>, t_list2>);

// 整数型が存在しない
using t_list3 = mpl::type_list<float, double, void>;
static_assert(std::is_same_v<extract_integral_type<t_list3>, mpl::ignore_type>);

int main() {}
```

## remove_if
```cpp
namespace tuutil::mpl {
    template <class Pred, class TypeList>
    struct remove_if {
        using type = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class Pred, class TypeList>
    using remove_if_t = remove_if<Pred, TypeList>::type;
}
```
- テンプレートパラメータ
    - Pred - [`mpl::quote`](MplMetaCallback#quote)または[`mpl::bind`](MplMetaCallback#bind)実行済みで、型テンプレートパラメータを1つだけ受け取り、真偽判定可能なコンパイル時メンバ定数`value`を返すメタ関数。
    - TypeList - 型テンプレートパラメータパックを持つ型
- メンバ
    - type - 結果の型

### 概要
`TypeList`で指定した型が持つパラメータパックの内、`Pred`の結果が`true`であるを削除します。  
`Pred`の結果が全て`true`の場合は、結果が[`mpl::ignore_type`](MplClasses#ignore_type)となります。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

template <class TypeList>
using remove_integral_type = mpl::remove_if_t<mpl::quote<std::is_integral>, TypeList>;

// 整数型のみ削除
using t_list1 = mpl::type_list<int, char, float, double>;
static_assert(std::is_same_v<remove_integral_type<t_list1>, mpl::type_list<float, double>>);

// 全て整数型だった場合
using t_list2 = mpl::type_list<int, char, short>;
static_assert(std::is_same_v<remove_integral_type<t_list2>, mpl::ignore_type>);

// 整数型が存在しない場合、パラメータパックの内容に変更はない
using t_list3 = mpl::type_list<float, double, void>;
static_assert(std::is_same_v<remove_integral_type<t_list3>, t_list3>);

int main() {}
```

## unique
```cpp
namespace tuutil::mpl {
    template <class List>
    struct unique {
        using type = ...;
    };

    // 直接型の実行結果を取り出すエイリアス。
    template <class List>
    using unique_t = unique<List>::type;
}
```
- テンプレートパラメータ
    - List - 型テンプレートパラメータパックまたは、非型テンプレートパラメータパックを持つ型
- メンバ
    - type - 結果の型

### 概要
`List`が持つテンプレートパラメータパックの内、重複する要素を削除します。  
なお、非型テンプレートパラメータパックの場合、値と型がどちらも等しいものを重複しているとみなします。

### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

using t_list = mpl::type_list<int, int, char, int, float, double, float>;
static_assert(std::is_same_v<mpl::unique_t<t_list>, mpl::type_list<int, char, float, double>>);

// 非型テンプレートパラメータパックの場合、値と型がどちらも等しいものを重複しているとみなす
using v_list = mpl::value_list<int(1), int(2), char(2), int(1), float(1), double(1), float(1)>;
static_assert(std::is_same_v<mpl::unique_t<v_list>, mpl::value_list<int(1), int(2), char(2), float(1), double(1)>>);

int main() {}
```

## is_unique
```cpp
namespace tuutil::mpl {
    template <class List>
    struct is_unique {
        static constexpr bool value = ...;
    };

    // 直接値の実行結果を取り出すエイリアス。
    template <class List>
    constexpr auto is_unique_v = is_unique<List>::value;
}
```
- テンプレートパラメータ
    - List - 型テンプレートパラメータパックまたは、非型テンプレートパラメータパックを持つ型
- メンバ
    - value - 結果の値

### 概要
`List`が持つテンプレートパラメータパックの内、重複する要素が存在しない場合結果が`true`となります。
なお、非型テンプレートパラメータパックの場合、値と型がどちらも等しいものを重複しているとみなします。


### 例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 型に重複がある
using t_list1 = mpl::type_list<int, int, char, int, float, double, float>;
static_assert(!mpl::is_unique_v<t_list1>);

// 型に重複がない
using t_list2 = mpl::type_list<int, char, float, double, void>;
static_assert(mpl::is_unique_v<t_list2>);

// 値に重複がある
using v_list1 = mpl::value_list<int(1), int(2), char(2), int(1), float(1), double(1), float(1)>;
static_assert(!mpl::is_unique_v<v_list1>);

// 値に重複がない
using v_list2 = mpl::value_list<int(1), int(2), char(2), float(1), double(1), nullptr>;
static_assert(mpl::is_unique_v<v_list2>);

int main() {}
```
