Welcome to the amber wiki!

## Firefox の設定でメモリ使用量に影響がある (ありそう) なもの

e10sを有効化しない、有効化時もプロセス数を減らす:
* browser.tabs.remote.autostart = false
* browser.tabs.remote.autostart.2 = false
* dom.ipc.processCount = 1
  * https://www.ghacks.net/2016/07/22/multi-process-firefox/
  * http://www.erahm.org/2016/02/11/memory-usage-of-firefox-with-e10s-enabled/

キャッシュ系の設定:
* nglayout.debug.disable_xul_fastload = true
* browser.cache.memory.enable=false
  * http://kb.mozillazine.org/Browser.cache.memory.enable
* browser.cache.memory.capacity = 0 / 2048 etc.
  * http://kb.mozillazine.org/Browser.cache.memory.capacity
* browser.cache.offline.enable = false
  * http://kb.mozillazine.org/Browser.cache.offline.enable
* browser.sessionhistory.max_total_viewers = 0
  * http://kb.mozillazine.org/Browser.sessionhistory.max_total_viewers

## about:config リファレンス
MozillaZine のリファレンスが充実している

* [MozillaZine KB - About:config entries](http://kb.mozillazine.org/About:config_entries)

## about:memory
Firefox の仕様メモリ分析は about:memory で見るのが基本 (GC/CC 実行などの解放処理も)。その出力について詳しくは MDN 参照:

* [MDN - about:memory](https://developer.mozilla.org/en-US/docs/Mozilla/Performance/about:memory)

## その他
* [MDN - Memory reporting](https://developer.mozilla.org/en-US/docs/Mozilla/Performance/Memory_reporting)
