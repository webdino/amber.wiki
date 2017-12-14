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
* http://kb.mozillazine.org/About:config_entries