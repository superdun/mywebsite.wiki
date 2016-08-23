wsgi 下 app不走app.run(),debug也比较困难，使用：

    from werkzeug.debug import DebuggedApplication
    app.wsgi_app = DebuggedApplication(app.wsgi_app, True)

> http://stackoverflow.com/questions/10364854/flask-debug-true-does-not-work-when-going-through-uwsgi