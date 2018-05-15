# 事前準備
## パッケージ等インストール
* Rstudioでrmarkdownパッケージをインストールする  
* PCにpandocをインストールする  
macでhomebrewが入っているならterminalで下記コマンド実行するとインストールされる  
brew install pandoc  

## インストール確認
RStudioのコンソールに下記2行をコピペし、Enter押下後TRUEと表示されればOK  	
library(rmarkdown)  
pandoc_available()  
# 参考URL
## 全般
R Markdownで楽々レポートづくり  
http://gihyo.jp/admin/serial/01/r-markdown
## 書式
pandoc拡張マークダウン  
http://sky-y.github.io/site-pandoc-jp/users-guide/#pandocs-markdown