Inside etc/supervisor.conf at the bottom this is the configuration:

```[program:gunicorn]
command=/home/ec2-user/miniconda3/envs/flask_server/bin/gunicorn --bind 0.0.0.0:8000 server:app
directory=/home/ec2-user/mtlfs_flask_server
user=ec2-user
autostart=true
autorestart=true
stdout_logfile=/var/log/supervisor/gunicorn.log
redirect_stderr=true

[program:api_receiver]
command=node server.js
directory=/home/ec2-user/expresslanes-api/api
user=ec2-user
autostart=true
autorestart=true
stdout_logfile=/var/log/supervisor/node_server.log
redirect_stderr=true```