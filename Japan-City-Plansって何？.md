### Japan City Plansって何？

テキサス大学図書館で[Public Domainで公開](http://www.lib.utexas.edu/maps/ams/japan_city_plans/)されている、70年前の米軍占領下に米陸軍が作成した、日本の都市地図です。  
当時の米軍で主流だった、[基準緯線を北緯40.5度、基準経線を8度刻みで採った単位ヤード、測地系NAD27の多円錐図法](http://forums.groundspeak.com/GC/index.php?showtopic=86678&st=0&p=1215367&#entry1215367)で描かれていますが、その投影情報を元に投影変換しても、他の地図と綺麗に重なり合わず、その原因が不明でした。  
が、[私（こちずふぁんことOHTSUKA Ko-hei）](https://github.com/kochizufan)は「当時の米軍は占領政策を急ぐ関係上、独自に日本中を測量し直す余裕などなかったのではないか」という仮説の元、「日本の陸軍測量部の旧日本測地系による測地成果の値を、そのままNAD27の値として輸入し、多円錐図法に投影した」というストーリーに沿って逆変換したところ、ほぼ現行地図に重ね合わせる事ができ、おそらく仮説が正しかった事が示され、またJapan City PlansをWeb地図等に投影変換する事も可能になりました。  
![岡山付近のJapan City Plans地図](images/okayama_jcp.png)  
![上記と同じ範囲のOpenStreetMap地図](images/okayama_osm.png)  
上記のあたりの経緯は、別のブログによって詳しく記述しておりますので、ご興味のある方はご覧ください。
* [『Japan City Plans』古地図の投影系パラメータ推定にご協力お願いします](http://d.hatena.ne.jp/kochizufan/20130216/1360968220)
* [『Japan City Plans』の投影変換は、ゴリゴリ計算ではなく歴史を巻き戻して解決しました](http://d.hatena.ne.jp/kochizufan/20130220/1361390148)

本プロジェクトは皆さんから、Japan City Plansの各地図に対する座標値メタデータ取得などの労力を手分けして広く分担していただき、Japan City Mapsを全て誰もが使えるPublic Domain, CC0の地図データ化しよう、という事を目的に運用しています。

