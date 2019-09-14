# 参考)
[Djangoを最速でマスター](https://qiita.com/gragragrao/items/373057783ba8856124f3)　
[Djangoプロジェクト構造](https://qiita.com/aion/items/ca375efac5b90deed382)　
[settings.py周り](https://qiita.com/jp_ibis/items/0ac1ba8aba1398f2a492)　
[多言語対応](https://narito.ninja/blog/detail/86/)　
[多言語対応2](https://7me.oji.0j0.jp/2018/05/24/django-i18n-locale-language-code/)　

# インストール
pip install django
pip install --upgrade django
pip install django-admin-tools

# プロジェクト作成
python3 manage.py migrate
django-admin startproject hello_django

# アプリ作成
cd hello_django
python manage.py startapp site01/index

# C:\_Program\wg\GitHub\hello_django\hello_django\settings.py
# へ以下を追加
INSTALLED_APPS = [
    'django.contrib.admin',
     :
    'site01' # 追加
]'

# ページを表示してみる
python manage.py runserver 8000

