+++
title = "我在 Monash 的一年"
date = 2026-06-19T23:16:52+10:00
categories = []
tags = []
draft = true
showToc = true 
summary = ""
+++

這週四結束了第二學期的最後一門演算法期末考，我在 Monash 的第一年也正式結束了。利用這個機會，來回顧一下這一年來的生活。

我在 2024 年從北科大五專部畢業後，決定出國留學，來到澳洲墨爾本的 Monash University 念 Computer Science。當時因為比較晚申請，以及卡到了兵役，因此中間空檔了一年，在 2025 年 7 月正式開始在澳洲生活。

因為有五專學長的經驗，所以知道 Monash 是願意承認北科大的五專學分，因此我成功申請了 1.5 年的學分扺免。Bachelor of Computer Science 本身的修業時間是 3 年，所以最快只要 1.5 年就能畢業，不過由於畢業生簽證需要在澳洲本地就讀滿 2 年，因此我選擇了撤消半年的學份，總共會 Monash 念 2 年。

## 課程

在澳洲的大學跟台灣滿不一樣的是每門課的規畫。Monash 的一個學期 full-time study 是 4 門課，而每一門課一週都有大概 6 小時的課程時間，因此接近台灣一學期 24 學分的分量。

一個學期的上課週數是 12 週，中間會有一週期中假，接著 12 週後會有 3 週的期末考期，所以整個學期長度差不多是 16 週。

上課會分為大班的 Seminar 及 Workshop，或者是小班的 Applied 及 Lab。此外也有許多內容是錄影要在上課前先看完。不像是在台灣一間課通常只有一個教授與少數助教，在這裡每門課都有一個 Teaching Team，包含一個主導的 Chief Examiner，一到多位的 Lecturer，以及 10 位以上的 Teaching Assistant。同時一門課的學生通常也是百人以上。加上會跟馬來西亞分校一起上課（同樣的作業跟考試），所以一門課學生總人數可能會到 700 人（如演算法這門課）。

大班課的 Seminar 屬於一般的講課，而 Workshop 則是實作練習，通常需要先看完課程影片，在 Workshop 的時候做練習，像是解題或寫程式。大班課的出席是選擇性的，我自己是每堂課都會去。實體參與對於學習效果的幫助非常大，加上這裡的授課內容普遍都很不錯。

Applied 則是一班大約 20 人以內，會由 2 到 4 位助教帶領學生做練習。每週會有非常多個時段，可以選擇自己方便的時間參與，有些課你也可以一週去多個 applied（如果你覺得練習不夠）。理論課如數學（Foundation of Computing）、計算理論（Theory of Computation）、演算法（Algorithms and data structures）的 applied 課都是分成小桌一起解問題。Applied 課本身不會打分，題目通常是前一週的課程內容。解題的過程能幫助你強化你的理解。而且我發現這裡很強調溝通能力，你不只是需要找到答案，你還必須有能力將它表達出來讓別人能理解。在小組共同解題的過程，彼此溝通討論想法，幫助我練習以英文表達思維過程。

我的 Specialisation 是 Algorithm and Software （以前叫作 Advanced Computer Science）。我因為扺免了大部分一年級的課，所以只剩下兩門 1 開頭的是一年級的課。

這一年我總共修了 8 門課程。

2025 S2：

1. FIT1049 IT Professional Practice (必修)
2. FIT1058 Foundation of Computing (必修)
3. FIT2100 Operating System (選修)
4. FIT2102 Programming Paradigm (ALG 必修)

2026 S1：

1. FIT2004 Algorithms and data structures (必修)
2. FIT2014 Theory of Computing (必修)
3. FIT3173 Software Security (選修)
4. FIT3175 Usability (選修)

以下分享幾門我特別喜歡的課程。

### FIT2102 Programming Paradigm

這門課的主題是函數式程式設計（Functional Programming）。這是一個很久以來我一直想學的主題，不過要理解它的門檻不低，所以之前一直沒有機會深入鑽研。

這門課有很好的課程編排，一開始先從 JavaScript 與 TypeScript 開始，讓你學習 FP 的基礎觀念和模式，例如 array 的 map, reduce，以及 recursion 的寫法。期中作業是用 RxJS 做一個 Flappy Bird 的遊戲，非常考驗寫程式的能力，但也非常有趣。

到了第六週，正式開始學 Haskell，一個純粹 functional programming 的語言。Haskell 的語法跟 C-like 的所有語言都差很多，所以一開始完全看不懂，不過在前幾週的準備下，在搞懂語法後，就能很快上手了。後面幾週講到了 Typeclasses、fmap、applicative、monad 這些進階主題，讓人大開眼界，讓你理解到除了 OOP 以外，原來還可以用這種方法解決問題。

期末作業更是精采，要用 Haskell 寫一個 Universal Parser，輸入任何的 BNF grammar（一種定義程式語言文法的格式），你要輸出一個能解析這種語言的 Haskell parser 程式碼。也就是說，你要寫產生 Haskell 程式碼的 Haskell 程式！這樣的專案相當於是 lex + yacc，是我想像不出自己能做出來的內容，而竟然是我們的期末作業？然而實際做下去後發現，由於 Haskell 語言的設計，透過 Haskell 做字串的 pattern matching 是非常簡潔而優雅的，你需要輸出的 parser 程式碼，實際上會跟輸入的 BNF 文法有近乎 1:1 的結構關係。這樣的專案，充分的發揮了 Haskell 的長處，我認為是設計的非常精妙的期末作業。

### FIT2004 Algorithms and data structures

### FIT2014 Theory of Computing


## Student Team

在 Monash 有著 Student Team 的制度，它有點像是由學生組成的工作團隊，跟社團這樣比較休閒與社交性質不同，student teams 是非常工作跟專業取向的。你需要面試才能加入，有每週 8 小時的 time commitment，並且這 student team 的專案常有機會跟業界合作，甚至接到業界的 contract。

我這一年都在參與 BiOM （Biological Observation Monash），從第一學期的 Project Lead，到現在成為 Team Lead。一路上有非常多的收穫，內容很多，我將會在另一篇文章分享。

我覺得加入 BiOM 是我來到 Monash 最大的收穫，它讓我有機會接觸許多教授、業界人士，練習職場的溝通，同時也結交知心的好友。也是透過 BiOM，讓我在這裡找到了自己的歸屬。