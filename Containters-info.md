docker run -d --name models -p 8001:8000 -v /home/trinity/stuff-models:/app --link mysql:db tp33/django:1.1 mod_wsgi-express start-server stuff/wsgi.py


docker run -d --name exp -p 8002:8000 -v /home/trinity/stuff-exp/refer_exp:/app --link kafka:kafka --link es:es --link models:models-api tp33/django:1.1 mod_wsgi-express start-server refer_exp/wsgi.py
