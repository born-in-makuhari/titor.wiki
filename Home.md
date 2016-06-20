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

#### パッケージを増やすには

- 使うパッケージはrequirements.txtに記録する。
- バージョン指定(==1.0など)は書かなくてもOK。
- 書かない場合、最新版を使うことになる。

#### 必要なパッケージをインストールするには

```
pip install -r requirements.txt
```

#### requirements.txtを生成するには

```
pip freeze > requirements.txt
```

ワンコマンドで生成できるが、生環境で実行するといらないパッケージがドバドバ出てしまう。

そのため、

- virtualenvを使って**仮想python環境**に切り替えて、
- 必要最低限のパッケージを`pip install`して、
- `pip freeze`

するとよいです。

- 参考：　https://devcenter.heroku.com/articles/deploying-python#set-up-a-virtual-environment
    - 「Set up a vitrual environment」
    - 「Declare app dependencies」