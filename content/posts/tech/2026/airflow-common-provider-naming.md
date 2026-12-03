Title: Airflow 整合套件那幾個 Common 的，真的這麼 Common 嗎？
Date: 2026-12-03 00:00 +0800
Category: Tech
Tags: Airflow, Airflow 開發生情報
Slug: airflow-common-provider-naming
Authors: Wei Lee
Lang: zh-tw
Status: draft

前一段時間才把 Provider 這個詞翻譯成整合套件，連我自己都還沒習慣

👉 原文: [Airflow AI Provider Verbiage](https://lists.apache.org/thread/tkn0r2cfv182x5qznbm6j3t3bon274t5)

<!--more-->

## 本文

Airflow 有幾個整合套件的名稱都以 `Common` 開頭，像是 `Common SQL` 和 `Common IO`
還有最近很積極在開發的 `Common AI`

雖然這些套件的原始碼都放在 `providers/common` 目錄下，但文件上也有必要跟著這樣叫嗎？

Ryan Hatter 覺得，在文件中使用 `Common` 這個詞，容易讓人誤以為它們只提供一些通用功能
而且這也只是實作細節，使用者根本 Dot Car
以後直接叫它們 SQL、IO、AI 整合套件就好了吧

這個提議大致上都得到了蠻正面的回應
討論也從文件上的命名延伸到了套件本身的命名
Jarek 更是已經在 PyPI 上保留了較短的套件名稱，並提議將舊套件改成只依賴新套件的轉接套件

## 我怎麼想

聽起來是蠻好的
我尤其不喜歡 `Common AI` 這個名字
`Common SQL` 和 `Common IO` 不能說是喜歡，但也沒那麼討厭

倒是 `common.compat` 就蠻適合保留原名的，這本來就是主要供 Airflow 內部處理相容性問題的套件
