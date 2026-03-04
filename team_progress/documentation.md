PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> pip install django
Collecting django
  Downloading django-6.0.2-py3-none-any.whl.metadata (3.9 kB)
Collecting asgiref>=3.9.1 (from django)
  Downloading asgiref-3.11.1-py3-none-any.whl.metadata (9.3 kB)
Collecting sqlparse>=0.5.0 (from django)
  Downloading sqlparse-0.5.5-py3-none-any.whl.metadata (4.7 kB)
Requirement already satisfied: tzdata in c:\users\hp\appdata\local\programs\python\python313\lib\site-packages (from django) (2025.1)
Downloading django-6.0.2-py3-none-any.whl (8.3 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 8.3/8.3 MB 189.2 kB/s eta 0:00:00
Downloading asgiref-3.11.1-py3-none-any.whl (24 kB)
Downloading sqlparse-0.5.5-py3-none-any.whl (46 kB)
Installing collected packages: sqlparse, asgiref, django

[notice] A new release of pip is available: 24.3.1 -> 26.0.1
[notice] To update, run: python.exe -m pip install --upgrade pip
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> python.exe -m pip install --upgrade pip
Requirement already satisfied: pip in c:\users\hp\appdata\local\programs\python\python313\lib\site-packages (24.3.1)
Collecting pip
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1.8/1.8 MB 151.9 kB/s eta 0:00:00
Installing collected packages: pip
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 1.8/1.8 MB 151.9 kB/s eta 0:00:00
Installing collected packages: pip
Installing collected packages: pip
  Attempting uninstall: pip
    Found existing installation: pip 24.3.1
    Uninstalling pip-24.3.1:
      Successfully uninstalled pip-24.3.1
Successfully installed pip-26.0.1
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> django-admin startproject
usage: django-admin startproject [-h] [--template TEMPLATE] [--extension EXTENSIONS] [--name FILES] [--exclude [EXCLUDE]] [--version] [-v {0,1,2,3}]
                                 name [directory]
django-admin startproject: error: You must provide a project name.
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> django-admin startproject team_progress
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> django-admin startproject team_progress .
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> startapp tasks
startapp : Le terme «startapp» n'est pas reconnu comme nom d'applet de commande, fonction, fichier de script ou       
programme exécutable. Vérifiez l'orthographe du nom, ou si un chemin d'accès existe, vérifiez que le chemin d'accès   
est correct et réessayez.
Au caractère Ligne:1 : 1
+ startapp tasks
+ ~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (startapp:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
 
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> django-admin startapp tasks
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> python manage.py runserver
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
March 02, 2026 - 20:04:10
Django version 6.0.2, using settings 'team_progress.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.

WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or ASGI server instead.
For more information on production servers see: https://docs.djangoproject.com/en/6.0/howto/deployment/
[02/Mar/2026 20:05:32] "GET / HTTP/1.1" 200 12068
Not Found: /favicon.ico
[02/Mar/2026 20:05:34] "GET /favicon.ico HTTP/1.1" 404 2215
[02/Mar/2026 20:06:23] "GET / HTTP/1.1" 200 12068
[02/Mar/2026 20:06:27] "GET / HTTP/1.1" 200 12068
[02/Mar/2026 20:06:28] "GET / HTTP/1.1" 200 12068
[02/Mar/2026 20:08:36] "GET / HTTP/1.1" 200 12068
Not Found: /favicon.ico
[02/Mar/2026 20:08:36] "GET /favicon.ico HTTP/1.1" 404 2215

 *  History restored 

Initialized empty Git repository in C:/Users/HP/OneDrive/Documents/Formation CRIA/projet_django/.git/
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        db.sqlite3
        manage.py
        tasks/
        team_progress/

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> git add .
PS C:\Users\HP\OneDrive\Documents\Formation CRIA\projet_django> 