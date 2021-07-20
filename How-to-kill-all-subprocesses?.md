```bash
pkill -f train.py
# or
kill -9 `ps -ef | grep train.py | grep -v grep | awk '{print $2}'`
```