# mpl クラス・コンテナ
mplにおける識別子やデフォルトのコンテナとして扱う想定で、空クラス・空テンプレートクラスを定義しています。

### 本ページで解説する機能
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

### 概要
型テンプレートパラメータパックを保持することが目的の空のテンプレートクラスです。  
TuUtilCpp内では、テンプレートパラメータパックを扱う際の標準的なコンテナとして使用していますが、`std::tuple`のような任意数の型テンプレートパラメータを指定可能なテンプレート型も同じように使用することが可能です。

## value_list
```cpp
namespace tuutil::mpl {
    template <auto... Values>
    struct value_list {};
}
```

### 概要
非型テンプレートパラメータパックを保持することが目的の空のテンプレートクラスです。  
