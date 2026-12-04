# 3. 市場表

- 見出し：`### 3. 市場表`
- 表の下の文は2行まで（1行120字まで。節の目安は1,300字）。
S&P 500、QQQ、SOX、SOXX、SMH、DRAM、SOXL、VIX、US10Y（^TNX）、USD/JPY、USD/KRW：終値、前日比、1週、SMA50乖離、SMA200乖離、RSI14、出来高比、高値からの下落率。
値は daily_signals.json の table から転記（再計算しない）。
- table の行の flags に `ahead_of_us_close` がある行（為替。遅い時刻の取得では、基準日より先の足になる）は、表の下の文に「USD/JPY と USD/KRW は米国の終値より先の足」と一言書く。印が無い日は書かない。
