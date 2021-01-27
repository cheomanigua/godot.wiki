Dictionaries contain a list of key-value pairs {"key" : "value"}. The key-value pairs can be of different types:
```
var inventory {
  "coin" : 5, 
  "gem" : 2,
  "color" : "green"
}
```

- `inventory["coin"]` will return **5**
- `inventory.coin` will return **5**
- `inventory.keys()` will return **[coin, gem, color]**
- `inventory.keys()[0]` will return **coin**
- `inventory.values()` will return **[5, 2, green]**
- `inventory.values()[0]` will return **5**
- `inventory` will return **{coin:5, gem: 2, color: green}**

- `inventory["coin"] = 2` will change the value of **coin** from **5** to **2**
- `inventory[1] = 2` is the same as above
- `inventory.coin = 2` is the same as above

- `inventory.["potion"] = 3` will create the key **potion** with the value **3**
- `inventory.potion = 3` is the same as above