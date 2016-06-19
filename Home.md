herokuで起動中
http://titor.herokuapp.com/

## 動くまで

1. pythonをいれる
1. `python manage.py syncdb`
1. `python manage.py runserver 8080`
1. http://127.0.0.1:8080 へアクセス

---
## パッケージ管理

今のところpipのみ。
requirements.txtを使う

### パッケージを増やすには

使うパッケージはrequirements.txtに記録する。

バージョン指定(==1.0など)は書かなくてもOK。

書かない場合、最新版を使うことになる。

### 必要なパッケージをインストールするには

```
pip install -r requirements.txt
```