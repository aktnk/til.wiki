* datetime64[ns]型をstrへ `df['datetime'].astype(str)`
* datetime64[ns]型を指定したフォーマットのstrへ `df['datetime'].dt.strftime('%Y年%m月%d日')`