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
|[クラス・コンテナ](MplClasses)|mplにおける識別子やデフォルトのコンテナとして扱う想定の空クラスです。|`ignore_type`, `type_list`, `value_list`|
|[メタ関数の高階関数化](MplMetaCallback)|畳み込みや`map`のような機能に、直接メタ関数を指定するのは使い勝手が悪いため、型テンプレートパラメータとして扱うことができるよう、メタ関数を変換します。|`quote`, `bind`, `apply`, `flip`, `relay`, `apply_list`|
|非型から型、テンプレートから型への変換|パラメータパックに型、非型、テンプレート型が入り混じっていると画一的に処理を行うことが困難です。そのため、mplではパラメータパックを型に統一した上で操作を行うことを前提としており、その前準備として型へ変換するための手段を用意しています。|`lift`, `liftv`, `apply`, `value_constant`, `get_empty_list`|
|[map](MplMap)|テンプレートパラメータパックの全要素に対して同じ処理を適用します。|`map`, `map_if`, `t_v_map`|
|[畳み込み](MplFold)|`std::accumulate`あたりのテンプレートパラメータパックバージョン。|`foldl`, `foldr`|
|[パラメータパックの操作・判定](MplOthers)|他、パラメータパックに対して操作や判定を行うメタ関数の解説です。|`count`, `count_if`, `find_if`, `exists`, `exists_if`, `index_of`, `push_back`, `push_front`, `reverse`, `has_type_parameters`. `copy`, `is_same_types`, `contains`, `get_front`, `concat_list`, `get`, `extract_if`, `remove_if`, `unique`, `is_unique`|
