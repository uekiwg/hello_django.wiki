# 参考)
# https://qiita.com/gragragrao/items/373057783ba8856124f3
# https://qiita.com/aion/items/ca375efac5b90deed382
# https://qiita.com/jp_ibis/items/0ac1ba8aba1398f2a492

# インストール
pip install django
pip install --upgrade django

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

