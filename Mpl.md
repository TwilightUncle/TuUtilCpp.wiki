# mpl
主にメタ関数によるテンプレートパラメータパックの操作や判定を行います。  
テンプレートパラメータパックを持つ型を、配列やリストのようなコンテナと同じように扱えることを目標としています。 

## ヘッダファイルと名前空間
|ヘッダファイル|名前空間|
|----|----|
|`tuutilcpp/mpl.hpp`|`tuutil::mpl`|

## リファレンス
|機能|概要|該当機能の識別子|
|----|----|----|
|[クラス・コンテナ](MplClasses)|mplにおける識別子やデフォルトのコンテナとして扱う想定の空クラスです。|[`ignore_type`](MplClasses#ignore_type), [`type_list`](MplClasses#type_list), [`value_list`](MplClasses#value_list)|
|[メタ関数の高階関数化](MplMetaCallback)|畳み込みや`map`のような機能に、直接メタ関数を指定するのは使い勝手が悪いため、型テンプレートパラメータとして扱うことができるよう、メタ関数を変換します。|[`quote`](MplMetaCallback#quote), [`bind`](MplMetaCallback#bind), [`apply`](MplMetaCallback#apply), [`flip`](MplMetaCallback#flip), [`relay`](MplMetaCallback#relay), [`apply_list`](MplMetaCallback#apply_list)|
|非型から型、テンプレートから型への変換|パラメータパックに型、非型、テンプレート型が入り混じっていると画一的に処理を行うことが困難です。そのため、mplではパラメータパックを型に統一した上で操作を行うことを前提としており、その前準備として型へ変換するための手段を用意しています。|`lift`, `liftv`, `apply`, `value_constant`, `get_empty_list`|
|[map](MplMap)|テンプレートパラメータパックの全要素に対して同じ処理を適用します。|[`map`](MplMap#map), [`map_if`](MplMap#map_if), [`t_v_map`](MplMap#t_v_map)|
|[畳み込み](MplFold)|`std::accumulate`あたりのテンプレートパラメータパックバージョン。|[`foldl`](MplFold#foldl), [`foldr`](MplFold#foldr)|
|[パラメータパックの操作・判定](MplOthers)|他、パラメータパックに対して操作や判定を行うメタ関数の解説です。|[`count`](MplOthers#count), [`count_if`](MplOthers#count_if), [`find_if`](MplOthers#find_if), [`exists`](MplOthers#exists), [`exists_if`](MplOthers#exists_if), [`index_of`](MplOthers#index_of), [`push_back`](MplOthers#push_back), [`push_front`](MplOthers#push_front), [`reverse`](MplOthers#reverse), [`has_type_parameters`](MplOthers#has_type_parameters). [`copy`](MplOthers#copy), [`is_same_types`](MplOthers#is_same_types), [`contains`](MplOthers#contains), [`get_front`](MplOthers#get_front), [`get_back`](MplOthers#get_back), [`concat_list`](MplOthers#concat_list), [`get`](MplOthers#get), [`extract_if`](MplOthers#extract_if), [`remove_if`](MplOthers#remove_if), [`unique`](MplOthers#unique), [`is_unique`](MplOthers#is_unique)|
|非型テンプレートパラメータパック、型テンプレートパラメータパックを両方操作可能なメタ関数|`tuutil::mpl`で定義されたメタ関数は、基本、型テンプレートパラメータパックを持つ型が対象ですが、一部のメタ関数は非型テンプレートパラメータパックを持つ型も対象とできるように実装しています。|[`count`](MplOthers#count), [`reverse`](MplOthers#reverse), [`is_same_types`](MplOthers#is_same_types), [`get_front`](MplOthers#get_front), [`get_back`](MplOthers#get_back), [`concat_list`](MplOthers#concat_list), [`get`](MplOthers#get), [`unique`](MplOthers#unique), [`is_unique`](MplOthers#is_unique)|

## 例
```cpp
#include <tuple>
#include <type_traits>
#include <tuutilcpp/mpl.hpp>

using namespace tuutil;

// テンプレートパラメータを埋めていないメタ関数を型と同じ文脈で利用できるようにする
using quoted_is_same = mpl::quote<std::is_same>;
static_assert(!std::is_same_v<quoted_is_same, int>);  // 型としてメタ関数のテンプレート引数に指定できる

// テンプレート引数を部分適用することによって、quoted_is_sameからint型か判定するメタ関数を作成する
using binded_is_int = mpl::bind<quoted_is_same, int>;

// quote及び、bindしたメタ関数を実行する
static_assert(mpl::apply_v<quoted_is_same, int, int>); // std::is_same_v<int, int>と同様
static_assert(mpl::apply_v<binded_is_int, int>); // int型の場合のみ真となる

using types = std::tuple<int, double, float, char, int, float>;

// 整数型を抽出
using integral_types = mpl::extract_if_t<mpl::quote<std::is_integral>, types>;
static_assert(std::is_same_v<integral_types, std::tuple<int, char, int>>);

// int型を除去
using not_int_types = mpl::remove_if_t<mpl::bind<mpl::quote<std::is_same>, int>, types>;
static_assert(std::is_same_v<not_int_types, std::tuple<double, float, char, float>>);

// 重複している要素を除去
using unique_types = mpl::unique_t<types>;
static_assert(std::is_same_v<unique_types, std::tuple<int, double, float, char>>);

// 一部メタ関数は非型テンプレートパラメータパックを持つ型の要素操作にも対応している
template <auto... VParameters> struct val_list {};
using values = val_list<int(1), double(1), int(2), int(1), char(1), double(1), float(1)>;

// valuesに対して要素の並びの反転、要素の左回転、重複している要素(値と型どちらも一致しているもの)の削除を順に行う
using result_values = mpl::relay_t<
    values,
    mpl::type_list<
        mpl::quote<mpl::reverse>,
        mpl::quote<mpl::rotatel>,
        mpl::quote<mpl::unique>
    >
>;
static_assert(std::is_same_v<result_values, val_list<double(1), char(1), int(1), int(2), float(1)>>);
```