# calculator

用 C++ 寫的四則運算計算機，以兩個 stack（運算子與數值）實作運算式求值。

## 功能

- 四則運算 `+ - * /`、次方 `^`、括號 `( )`、負數與小數
- 函式：`sin` `cos` `tan` `cot` `sec` `csc` `log` `exp`
- 兩種模式：
  - **direct**：直接輸入一行運算式，馬上算出答案
  - **file**：讀入一個運算式檔案，把結果寫到指定的輸出檔

## 編譯與執行

```bash
g++ -std=c++17 -o calculator src/calculate.cpp
./calculator
```

執行後會先問模式：

```
Choose your mode:direct
3+4*(2-1)^2
Answer is 7
```

選 `file` 時，會接著詢問輸入檔名和輸出檔名。

## 專案結構

```
src/calculate.cpp   # 完整版計算機（主程式）
drafts/test.cpp     # 早期草稿：檔案模式的前處理
drafts/test1.cpp    # 早期草稿：只有 direct 模式的版本
```

`drafts/` 裡是開發過程留下的版本，不一定能單獨編譯。
