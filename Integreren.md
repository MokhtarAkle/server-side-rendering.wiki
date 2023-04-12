## Cyclic integratie

Het integreren van mijn project bestond uit het pushen van mijn project naar cyclic. Over het algemeen is dit een 1 klik proces maar in mijn geval begon ik met nodemon gebruiken en dit werkt niet in combinatie met cyclic als dit zich bevindt in het start script. Ik heb dus een ander "dev" script meegegeven waar nodemon mee gestart wordt en heb het start script als standaard Node gelaten.

```
  "scripts": {
    "dev": "nodemon ./bin/www",
    "start": "node ./bin/www"
  },
```