因為內容不夠長，所以沒寫在 medium 上

# 架構
![](https://raw.githubusercontent.com/linnil1/v_easily_broken/main/architecture.png)


# 介紹 Nuxt

[Nuxt](https://v3.nuxtjs.org/) 是 建立在 Vue 之上更方便的 Framework

Nuxt 除了把你常用的工具 e.g. vue-router, vuex, vue-meta 包好以外，還有一項很致命的優勢: Server-side rendering

1. Server-Side Rendering

可以參考這篇文件 https://nuxtjs.org/docs/concepts/nuxt-lifecycle/，就是在說明跟原來的 SPA (單頁網站) 不一樣的是，我們的網頁會在 server 端處理好後 (比如先跑完 created, fetch, mounted)，才傳給你，除了增加速度外(包括在API會在伺服器端直接 fetch)，更重要的是 meta tag 可以根據你的 url 跳正確的給你，所以 SEO 會比較好，單頁的你不管給什麼 url 都只會回傳同一份檔案，你看到不同內容是因為 javascript 幫你 render 對的頁面。

設定 meta 也很簡單，直接寫在 `pages/*.vue`ㄉ template part 就好了，default 的 meta tag 寫在 `nuxt.config.ts`
``` pug
  Title 易碎組 Easily Broken
  Meta(name='twitter:title'       content='易碎組 Easily Broken')
  Meta(name='twitter:description' content='易碎組 Easily Broken。 蘿絲跟玖依，兩位也就是從電視機跟罐子轉生為蘿莉組成的團體')
```

2. File-system Routing

其實不只 routing ，幾乎所有東西只是放在 正確的 Directory 就能動了，
所以在 config 中，就不用再重複設定一次了

比如說 Nuxt 會自己讀取 Vue.use `plugins/*` 裡面的套件，
會知道 `server/api/` 裡面會 handle 前端傳來的資訊(你可以設定往後端丟)，
會自己 import `components/*` 裡面的 vue single-file module，
`pages/*` 則是幫你處理好 vue-router 的東西。

在這個 project 中，我沒有用到過於複雜的 url，只用到這三個
```
/
/kyuuichi
/losmuteki
```

分別對應到，pages 資料夾的這三個，(所以即使我沒有 vue-router 的概念根本沒有關係)

``` bash
/app # ls pages
index.vue      kyuuichi.vue   losmuteki.vue
```

3. Server-Side Script

在這個 project 中，我把所有資料塞進 KV (等下會講為什麼)，所以並沒有傳統的資料庫，我只需要有一個 js 可以把 json 資料從 KV 拿出來

在 Nuxt 中，只要將這行放在 `server/api/query_kv` 就能從 `/api/query_kv` 拿取資料ㄌ

特別注意，這幾行是執行在 Cloudflare Worker 上的，如果你在 local 端執行，一定沒有那個 namespace ，所以請參考 README.md 寫的解法

``` typescript
export default async (req, res) => {
  const value = await easily_broken.get(req.url.slice(1), {type: "json"});
  return value;
}
```

4. Data Fetching

有了後端，有了前端(Vue 部分跳過，很多人講得很好)，我們需要一個程式，可以 created 階段執行 fetch 資料，無論是在 client (瀏覽器)端 或者 server 端

這時候 Nuxt 提供了 `useFetch` 讓你輕鬆的拿取資料，也是一樣寫在 Vue object 裡

``` javascript
  async setup() {
    const [{ data: tweets }, { data: tweets_articles }] = await Promise.all([
        useFetch('/api/query_kv/both', {method: "GET"}),
        useFetch('/api/query_kv/articles', {method: "GET"})
    ])
    return {
        tweets, tweets_articles
    }
  },
```

5. Data storage (CloudFlare KV)

這個專案，我把資料通通存進 Cloudflare Worker KV (key-value)，

我分成四個 key 去存，分別對應到四個頁面(後來改成三個頁面)

每個 value 都是一長串 json-encoded 的 text，因為不是 SQL 所以 query 一次就會拿到所有資料，

還好沒關係，除了我分成 4 個 part 縮小範圍以外，這次 project 中資料不大

實驗是成功的，都能跑起來，所以就省了開一個 Database instance 的錢，讚


# 結論

綜合上面幾點，就是為什麼這次要玩 Nuxt + KV 的主要原因

還外加 deployment 的 storage, server-side render, API 都放在 Cloudflare Worker，CF全餐!

最後要感謝所有玖蘿圖的繪師，有這些圖，這個網站變得更漂亮、更有意義

### 一個月後
後來發現，為什麼 nuxt 的 hot-reloading 速度比之前開發相比變得超快，
是因為 Nuxt 內部有自動使用新開發的 [Vite](https://vitejs.dev/)，
有別於 webpack 的 bundle(可以想像是一層翻譯，翻譯的時候需要所有的檔案一起翻)， Vite 直接使用 es-module 也就是沒有翻譯問題(當然假設開發人員是用有支援的瀏覽器)，當改變檔案時，也只需要更新那個 module 就好ㄌ，所以快很多。果然無腦用別人統整好的架構(Nuxt)是很輕鬆寫意的，即使前端知識不足也沒關係。

## 尤其感謝 
* 米自犬 ([@miziquan_naiali](https://twitter.com/miziquan_naiali)) 提供封面圖
* 九壹 ([@kyuuichi0091](https://twitter.com/Kyuuichi0091)) 提供封面圖
* 呼嘯而過 ([@kagayaki720](https://twitter.com/kagayaki720)) 提供文字介紹