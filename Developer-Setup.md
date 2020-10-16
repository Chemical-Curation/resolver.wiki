Resolver developer setup

```
conda create -n resolver python=3.8
conda activate resolver
pip install -r requirements.txt
pip install -e .

docker-compose build

api db upgrade
api init
api run
```



