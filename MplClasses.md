# mpl クラス・コンテナ
mplにおける識別子やデフォルトのコンテナとして扱う想定で、空クラス・空テンプレートクラスを定義しています。

### 目次
- [ignore_type](#ignore_type)
- [type_list](#type_list)
- [value_list](#value_list)

## ignore_type
```cpp
namespace tuutil::mpl {
    struct ignore_type {};
}
```

### 概要
検索結果が存在しない、抽出結果が空などの状態を示す識別子として定義された空クラスです。

### 出現例
```cpp
#include <type_traits>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

constexpr auto not_exists_float = std::is_same_v<
    typename mpl::index_of<float, mpl::type_list<int, double, void>>::type,
    mpl::ignore_type
>;
static_assert(not_exists_float, "float is not exists.");

int main() {}
```

## type_list
```cpp
namespace tuutil::mpl {
    template <class... Types>
    struct type_list {};
}
```

- テンプレートパラメータ
    - Types - 任意数の型テンプレートパラメータ

### 概要
型テンプレートパラメータパックを保持することが目的の空のテンプレートクラスです。  
TuUtilCpp内では、テンプレートパラメータパックを扱う際の標準的なコンテナとして使用していますが、`std::tuple`のような任意数の型テンプレートパラメータを指定可能なテンプレート型も同じように使用することが可能です。

### 例
```cpp
#include <vector>
#include <string>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 任意数の型を指定可能
using type_list1 = mpl::type_list<int, double, std::vector<float>>;
using type_list2 = mpl::type_list<void, std::string, char, long, std::true_type>;
using type_list3 = mpl::type_list<short>;

// 型以外をテンプレートパラメータに指定しているため、以下コメントアウトを外すとコンパイルエラー
// using ng_type_list1 = mpl::type_list<int, 1>;
// using ng_type_list2 = mpl::type_list<int, std::vector>;

int main() {}
```

## value_list
```cpp
namespace tuutil::mpl {
    template <auto... Values>
    struct value_list {};
}
```

- テンプレートパラメータ
    - Types - 任意数の非型テンプレートパラメータ

### 概要
非型テンプレートパラメータパックを保持することが目的の空のテンプレートクラスです。  
実際にどのような値を非型パラメータとして指定可能であるかは[非型テンプレートパラメータとしてクラス型を許可する
](https://cpprefjp.github.io/lang/cpp20/class_types_in_non-type_template_parameters.html)を参照。  
※https://cpprefjp.github.io/ より

### 例
```cpp
#include <array>
#include <tuutilcpp/mpl.hpp>
using namespace tuutil;

// 任意数の非型パラメータを指定可能
using value_list1 = mpl::value_list<1, 5., 'c', nullptr>;
using value_list2 = mpl::value_list<[](){ return 5; }, std::array{'a', 'b', 'c'}>;
using value_list3 = mpl::value_list<std::false_type{}>;

// 非型パラメータ以外をテンプレートパラメータに指定しているため、以下コメントアウトを外すとコンパイルエラー
// using ng_value_list1 = mpl::value_list<1, int>;
// using ng_value_list2 = mpl::value_list<1, std::array>;

int main() {}
``` 
