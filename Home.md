商品 products

```
[products]z
  {documents}
    [items]
      {$uniqueId}
        name           (string) 商品名
        furigana       (string) 商品名かな
        code           (string) 商品コード
        body           (string) 本文
        note           (string) 備考欄（オーダーメールに転記）
        reducedTaxRate (string) 軽減税率（使用しない）
        singlePrice    (string) 単価
        singleSku      (string) SKU
        organization {
          id          (string) 組織ID
          code        (string) 組織コード
          company     (string) 組織名
          companyKana (string) 組織名かな
        }
        productGroup {
          id          (string) 商品グループID
          code        (string) 商品コード
          name        (string) 商品グループ名 // 塗料, 建材
        }
        productBranch1 {
          id          (string) 商品カテゴリID
          code        (string) 商品カテゴリコード
          name        (string) 商品カテゴリ名
          productGroupId
        }
        productBranch2 {
          id          (string) 商品タイプID
          code        (string) 商品タイプコード
          name        (string) 商品タイプ名 // 下地材など
          productGroupId
          productCategoryId
        }
        image { // - アップロードされた画像リストから選択する形式にする
          id          (string) 商品画像ID
          //type      (string) MIMEタイプ
          thumbUrl  (string) サムネイルURL
          url       (string) ファイルURL
          //path      (string) ファイルパス
          name      (string) ファイル名
          //size      (string) ファイルサイズ
        }
        images [ // - アップロードされた画像リストから選択する形式にする
          {
            type      (string) MIMEタイプ
            thumbUrl  (string) サムネイルURL
            url       (string) ファイルURL
            path      (string) ファイルパス
            name      (string) ファイル名
            size      (string) ファイルサイズ
          }
        ]
        catalog [ // - アップロードされた画像リストから選択する形式にする
          {
            type      (string) MIMEタイプ
            thumbUrl  (string) サムネイルURL
            url       (string) ファイルURL
            path      (string) ファイルパス
            name      (string) ファイル名
            size      (string) ファイルサイズ
          }
        ]
        colorTextMode  (bool) カラーの手入力
        colorGroupMode (bool) カラーの選択
        colorGroup {
          id          (string) カラーID (*document Id)
          name        (string) カラー名
          displayName (string) カラー表示名（メーカーなど識別用）
          colors[
            {
              name     (string) カラー名
              hex      (string) ff0000
              colorUrl (string) カラー画像URL
            }
          ]
        }
        //has {
        //  Branches    (bool) 商品バリエーションの有無
        //  Grosses     (bool) 艶の項目の有無
        //  Volumes     (bool) 内容量の項目の有無
        //  Quantities  (bool) 入数の項目の有無
        //  Colors      (bool) 色の項目の有無
        //}
        //branches [
        //  {
        //    branchSku   (string) SKU
        //    gloss {
        //      id        (string) 艶ID
        //      label     (string) 艶テキスト
        //    }
        //    volume {
        //      id        (string) 内容量ID
        //      label     (string) 内容量テキスト
        //    }
        //    quantity  {
        //      id        (string) 入数ID
        //      label     (string) 入数テキスト
        //    }
        //    color       (string) 色番号/日塗工番号
        //    colorCode   (string) 色名
        //    branchPrice (string) 単価
        //  }
        //]
  {productGroups}
    [items]
      {$uniqueId}
        name           (string) グループ名
        code           (string) グループコード
  {productCategories}
    [items]
      {$uniqueId}
        name           (string) カテゴリ名
        code           (string) カテゴリコード
        productGroupId (string) 親グループ名
  {productTypes}
    [items]
      {$uniqueId}
        name           (string) 商品タイプ名
        code           (string) 商品タイプコード
        productGroupId (string) 親グループId
        productCategoryId (string) 親カテゴリId
```

## 商品画像（商品画像が登録されていない場合）

商品のダミーイメージは以下をお使いください。
文言変更の要望が予想されますので、以下URLを直接読み込んでください。

### 一覧用サムネイル

```
https://firebasestorage.googleapis.com/v0/b/dev-jpaintm-app.appspot.com/o/dummy_images%2Fnoimage-thumb.png?alt=media
```

### 詳細画像

```
https://firebasestorage.googleapis.com/v0/b/dev-jpaintm-app.appspot.com/o/dummy_images%2Fnoimage.png?alt=media
```


![image][68518]

![image][68519]